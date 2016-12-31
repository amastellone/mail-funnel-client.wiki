Mail-Funnel Client Documentation.


## Funnel-Builder System Architecture

**Funnel-Builder Javascript Application**

The Funnel-Builder is built using the JQuery Flowchart Library, here is the API -  https://github.com/sdrdis/jquery.flowchart

The javascript flowchart (canvas) is built from a JSON String, that specifies where each node is placed on the chart, and the functionality of each node (The JS Callback when a node is selected).

When a node is selected, it can be edited, which launches a modal window. The modal windows and their content are generated when the page is loaded, and hidden, until the node is selected and the edit button is clicked, and then that node's modal window is displayed with it's data populated in the form.

The issue came up with the XY Axis of each node. When the page is loaded, each  The Node's X and Y Axis need to be calculated based on the window size (width). So the issue is that the controller constructs the JSON String and passes it down to the view.

Controller (Constructs JSON String)  -->> View (Uses JSON String)

The issue is that the Window width is loaded in the View. After the JSON String to build the Flowchart's Canvas was already built, including each Node's XY Coordinate. So we needed a way to pass the width of the window to the code API that builds the Canvas. So the system was re-designed like this.

Controller -> View -> AJAX (On-Load) -> FunnelBuilder-API -> Returns Canvas JSON -> View Re-Generates Canvas w/ JSON
  
**Controller:** Campaign ID variables passed down to view.  
**View:** Gets the Campaign_ID, Hook_ID, App_ID and calculates the window width. Makes an AJAX Call immediately, passing all that data  
**AJAX-Call:** The AJAX Call is made to the Client's local JSON API Server, passing it those variables to construct the canvas.  
**Funnel-Builder local JSON API** Server running on Client: It takes those variables from the view, including the screen width and campaign ID, builds and returns the JSON String, for the canvas, from those values.  
**View**: The view receives the JSON built for the canvas, including the correctly placed node's XY coordinates, and it re-loads the canvas components from this JSON String.  

(** This all happens immediately on page-load, giving the appearance that is's happening when the page loads, but really, the pages loads and then it makes the JSON Call, and then it re-generates the chart)

**Client Funnel-Builder Chart JSON Server API:**  

```
  post '/fbapi_index' => 'funnel_builder#api_index'
  post '/fbapi_update' => 'funnel_builder#api_update'
  post '/fbapi_view' => 'funnel_builder#api_view'
  post '/fbapi_create' => 'funnel_builder#api_create'
  post '/fbapi_delete' => 'funnel_builder#api_delete'
```

**Edit / Update Node Feature**

Initially the modal windows were generated when the page loads, but hidden from the user, until the edit button was clicked, and then each Job's form would appear in a modal window. We ran into an issue with the XY coordinates where we had to implement AJAX, so we added that functionality here accordingly.

The page still generates all the edit-forms and their modal windows, hidden. But now, when a node is edited, when we click "Save", an AJAX call checks if the form content differs from the Job's actual data, and if it is, we know it's been updated and update the Job on the REST Server. Then we update the data saved in the modal window, and hide it again. We may remove the initially loaded data from the constructor all-togethor soon but not sure yet.


**New Node**
When a new node is created, it is placed on the chart. We can handle this two ways:  
A) When we create the node, we display an empty form, the user fills out the form, and when he submits it, we generate the Job on the server over REST and re-load the canvas with fresh data. This leaves less room for error.

B) Or we create the node, and leave it until the user saves the chart. When the user saves the chart, we iterate over the new nodes created, and add them all. 

**Delete Node**
  
A) Delete the node when the button is pressed, using AJAX, and then re-load the canvas with fresh data.  
B) Delete the nodes, then when the user saves the chart, iterate over the chart data and delete all the nodes that do not exist.

**Server-Side**

When we create, update and delete Jobs on the server, we are doing two things.   
A) Creating, updating or deleting a job from the Jobs table. This is the table that is primarily used for all Jobs.  
B) We are ALSO adding, deleting, or deleting-then re-adding (an update) Jobs from the Job queue, for the Resque job-queue worker that uses a Redis backend.

We use Resque-Scheduler which allows us to schedule jobs in the queue that will be executed in the future. We obviously add the entries in the future, based on the user selection in the Funnel-Builder when he creates / updates the job. The limitation here is that we can only create and delete entries from the job-queue. So to update jobs, we actually query the job(s) in the Redis Queue for that job, and delete them and then re-add them.

** Job-Queue and its relationship with the Jobs Table  **

When we add a job to the job-queue, if we are specifying that we want to run the job at a specified time for the next 3 days, we are creating 1 job in the job table, and adding 3 jobs to the queue. We are adding a job to the queue for each day. So if we want a job to execute thrice, we add a job for tomorrow, one in two days, and another in 3 days, all at the specified time.

**Data Integrity / Semaphore Locks**

To protect data integrity, we have also added a lock to each app using the funnel-builder. When we are modifying an app's job data, we set the lock on the app, on the server in the app table, to true. This means we are modifying the app's job data and prevents other clients logged-in from modifying the data at the same time and corrupting data. Furthermore, we get the last-modified time of the app, and we are adding functionality to constantly check that time (ever 5-10 seconds) using AJAX. If that time changes, it means that somebody else modified the data while we are in the funnel-builder - and to prevent data corruption, we notify the user and suggest he re-load the data because it may be corrupt.

**After jobs execute, notify the Jobs table its executed**

We need to add a function to the Resque job queue system that runs everytime after a job is executed. In Resque, you can add a hook to be run before, during and after a job is processed. We need to add a hook to run after the job is processed that modifies the Job in the Jobs table, and says how many times the jobs been run.


## Building the Canvas  (FB-API Index Action)

We need to create JSON to build the canvas. This creates a Campaign node, all it's job Nodes, and then creates the connections for all of them. First we iterate over the campaigns and print a node for each. Right now we just display 1 campaign, so this is simple, but the code was written to allow for multiple campaigns to be loaded into view by simply passing multiple Campaign ID's in through POST.  

```
		operators = Hash.new

		# TODO: Convert all Hash Keys to :key format and change from " to ' single quotes

		Campaign.where(hooks_constant_id: hook).each do |campaign|

			operator_title = ("campaign_" + count.to_s).to_s

			operators[operator_title] =
				 {
						"top"                  => top.to_s,
						"left"                 => "80",
						"multipleLinksOnInput" => "true",
						"properties"           => {
							 "title"   => "Campaign",
							 "inputs"  => {},
							 "outputs" => {
									"output_1" => {
										 "label" => campaign.name + " Jobs:",
									}
							 }
						}
				 }
			top                       = top + top_increment
			count                     += 1
		end
```

Here is the code to build the Jobs JSON. It iterates through the jobs, and builds each job with an ID corresponding to it's job ID in the database. It also builds a JobsLocal object to use in the View.  Right now the X increment (left_increment) is static, but there will be an algorithm that will generate the X increment based on the page-width, after we test this code a little further.

```
		left_increment  = 160
		right_increment = 160
		@left_decrement = right_increment

		# TODO: Choose funnel builder column_count from document width
		column_count    = 5

		count = 0
		Campaign.where(hooks_constant_id: hook).each do |campaign|

			left  = 0
			right = 0
			Job.where(app_id: appid, client_campaign: campaign.id).each do |j|
				if count % column_count == 0 && count != 0
					left  = 0
					right = 0
					top   = top + top_increment
				end
				p 'Adding Job ID ' + appid.to_s

				jl                  = JobLocal.new
				jl.local_identifier = 'job_' + j.id.to_s
				jl.hook_identifier  = campaign.hook_identifier
				jl.subject          = j.subject
				jl.content          = j.content
				jl.email_list_id    = j.email_list_id
				jl.app_id           = j.app_id
				jl.name             = j.name
				jl.client_campaign  = j.client_campaign
				@local_jobs << jl

				operator_title            = (jl.local_identifier).to_s
				operators[operator_title] =
					 {
							"top"                  => top.to_s,
							"left"                 => left.to_s,
							"multipleLinksOnInput" => "false",
							"properties"           => {
								 "title"   => "Email Job",
								 "inputs"  => {
										"input_1" => {
											 "label" => j.name
										}
								 },
								 "outputs" => {
										"output_1" => {
											 "label" => "Next Job:",
										}
								 }
							}
					 }
				left                      = left + left_increment
				right                     = right + right_increment
				count                     += 1
			end
			top = top + top_increment
		end
```  

Here we build the links for each:  

```
connections    = Hash.new
		link_count     = 0
		campaign_count = 0
		last_job_id    = 0
		Campaign.where(hooks_constant_id: hook).each do |campaign|
			firstjob = true
			Job.where(app_id: appid, client_campaign: campaign.id).each do |j|
				connector_title = ("link_" + link_count.to_s).to_s
				if firstjob
					connections[connector_title] =
						 {
								"fromOperator"  => "campaign_" + campaign_count.to_s,
								"fromConnector" => "output_1",
								"toOperator"    => "job_" + j.id.to_s,
								"toConnector"   => "input_1"
						 }
					campaign_count               += 1
					firstjob                     = false
				else
					connections[connector_title] =
						 {
								"fromOperator"  => "job_" + last_job_id.to_s,
								"fromConnector" => "output_1",
								"toOperator"    => "job_" + j.id.to_s,
								"toConnector"   => "input_1"
						 }
				end
				last_job_id = j.id
				link_count  += 1
			end
		end

		data = {
			 "operators" => operators,
			 "links"     => connections
		}

		final_json = JSON.pretty_generate({
			                               "data" => data
		                              })

		render json: final_json
```

We render the JSON for the API