[powerbiclient](https://github.com/microsoft/powerbi-jupyter/wiki#powerbiclient)
[Table of contents](https://github.com/microsoft/powerbi-jupyter/wiki#table-of-contents)
[Quick start](https://github.com/microsoft/powerbi-jupyter/wiki#Quick-start)
[Authenticate to Power BI and acquire an access token](https://github.com/microsoft/powerbi-jupyter/wiki#Authenticate-to-Power-BI-and-acquire-an-access-token)
[Authentication result](https://github.com/microsoft/powerbi-jupyter/wiki#Authentication-result)
[Import powerbiclient.authentication](https://github.com/microsoft/powerbi-jupyter/wiki#Import-powerbiclientauthentication)
[Create instance of Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-AuthenticationResult)
[Get access token](https://github.com/microsoft/powerbi-jupyter/wiki#get_access_token)
[Device Flow Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#Device-Flow-Authentication)
[Import DeviceCodeLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#Import-DeviceCodeLoginAuthentication)
[Create instance of Device Flow Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-DeviceCodeLoginAuthentication)
[Interactive Flow Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#Interactive-Flow-Authentication)
[Import InteractiveLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#Import-InteractiveLoginAuthentication)
[Create instance of Interactive Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-InteractiveLoginAuthentication)
[PowerBI report embedding widget](https://github.com/microsoft/powerbi-jupyter/wiki#PowerBI-report-embedding-widget)
[Report class](https://github.com/microsoft/powerbi-jupyter/wiki#Report-class)
[Import Report](https://github.com/microsoft/powerbi-jupyter/wiki#Import-Report)
[Create an instance of Power BI report](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-Report)
[Set a new access token for the report](https://github.com/microsoft/powerbi-jupyter/wiki#report-set_access_token)
[Set width and height of the report container in pixels](https://github.com/microsoft/powerbi-jupyter/wiki#report-set_size)
[Register a callback to a report event](https://github.com/microsoft/powerbi-jupyter/wiki#report-on)
[Unregister a callback for a report event](https://github.com/microsoft/powerbi-jupyter/wiki#report-off)
[Get a list of the report's pages](https://github.com/microsoft/powerbi-jupyter/wiki#get_pages)
[Get visuals list of the given page of the report](https://github.com/microsoft/powerbi-jupyter/wiki#visuals_on_page)
[Export the data of a given visual of the report](https://github.com/microsoft/powerbi-jupyter/wiki#export_visual_data)
[Get a list of applied report level filters](https://github.com/microsoft/powerbi-jupyter/wiki#get_filters)
[Add and update report level filters in the report](https://github.com/microsoft/powerbi-jupyter/wiki#update_filters)
[Remove all report level filters](https://github.com/microsoft/powerbi-jupyter/wiki#remove_filters)
[Get the list of the report's bookmarks](https://github.com/microsoft/powerbi-jupyter/wiki#get_bookmarks)
[Apply a bookmark by name on the report](https://github.com/microsoft/powerbi-jupyter/wiki#set_bookmark)
[Set a page as active](https://github.com/microsoft/powerbi-jupyter/wiki#set_active_page)
[Power BI quick visualization widget](https://github.com/microsoft/powerbi-jupyter/wiki#Power-BI-quick-visualization-widget)
[QuickVisualize class](https://github.com/microsoft/powerbi-jupyter/wiki#QuickVisualize-class)
[Create an instance of Power BI quick visualization](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-QuickVisualize)
[Set a new access token](https://github.com/microsoft/powerbi-jupyter/wiki#qv-set_access_token)
[Set width and height of the Power BI quick visualization container in pixels](https://github.com/microsoft/powerbi-jupyter/wiki#qv-set_size)
[Register a callback to a Power BI quick visualization event](https://github.com/microsoft/powerbi-jupyter/wiki#qv-on)
[Unregister a callback for a Power BI quick visualization event](https://github.com/microsoft/powerbi-jupyter/wiki#qv-off)
[Get saved report](https://github.com/microsoft/powerbi-jupyter/wiki#get-saved-report)
[Get dataset create configuration](https://github.com/microsoft/powerbi-jupyter/wiki#Get-dataset-create-configuration)
[Considerations and limitations](https://github.com/microsoft/powerbi-jupyter/wiki#Considerations-and-limitations)


[Quick start](https://github.com/microsoft/powerbi-jupyter/wiki#quick-start)
The below example shows how to:

Import Report class and authentication modules
Use device authentication to authenticate to Power BI
Embed report by group id and report id
# Import Report class
from powerbiclient import Report

# Import DeviceCodeLoginAuthentication class to authenticate to Power BI
from powerbiclient.authentication import DeviceCodeLoginAuthentication

# Initiate device authentication
device_auth = DeviceCodeLoginAuthentication(tenant_id) # tenant_id is an optional argument

# Set workspace Id and report Id
group_id="<YOUR_WORKSPACE_ID>"
report_id="<YOUR_REPORT_ID>"

# Create an instance of Power BI Report
# Use auth object
report = Report(group_id=group_id, report_id=report_id, auth=device_auth)

# Load the report in the output cell.
report


[Authenticate to Power BI and acquire an access token](https://github.com/microsoft/powerbi-jupyter/wiki#authenticate-to-power-bi-and-acquire-an-access-token)
The following section explains how to authenticate the user to enable report embedding.

[Import powerbiclient.authentication](https://github.com/microsoft/powerbi-jupyter/wiki#import-powerbiclientauthentication)
# Import authentication module
from powerbiclient import authentication

[Authentication result](https://github.com/microsoft/powerbi-jupyter/wiki#authentication-result)
Base class for available authentication methods. Not to be used explicitly.

class AuthenticationResult()


[__init__ AuthenticationResult](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-authenticationresult)
Create instance of Authentication

__init__(self)
Returns:

object - AuthenticationResult object. The authentication result object should be passed only to trusted code in your notebook.


[get_access_token](https://github.com/microsoft/powerbi-jupyter/wiki#get_access_token)
get_access_token(self, force_refresh=False)
Arguments:

force_refresh - whether to force refresh a new token or not, default is False
Returns:

string - access token
Example:

# Get the access token using authentication object
access_token = auth.get_access_token()


[Device Flow Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#device-flow-authentication)
Inherits from AuthenticationResult class. Obtain token by a device flow object.

class DeviceCodeLoginAuthentication(AuthenticationResult)
[Import DeviceCodeLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#import-devicecodeloginauthentication)
# Import DeviceCodeLoginAuthentication class
from powerbiclient.authentication import DeviceCodeLoginAuthentication

[__init__ DeviceCodeLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-devicecodeloginauthentication)
Create instance of Device Flow Authentication.

__init__(self, tenant_id=None)
Arguments:

tenant_id string - Optional. Id of Power BI tenant where your report resides. If not specified, the default tenant will be used.
Returns:

object - Device flow object. The device flow object should be passed only to trusted code in your notebook.
Example:

# Initiate device flow authentication
auth = DeviceCodeLoginAuthentication(tenant_id)


[Interactive Flow Authentication](https://github.com/microsoft/powerbi-jupyter/wiki#interactive-flow-authentication)
Inherits from AuthenticationResult class. Acquire token interactively i.e. via a local browser.

class InteractiveLoginAuthentication(AuthenticationResult)
[Import InteractiveLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#import-interactiveloginauthentication)
# Import InteractiveLoginAuthentication class
from powerbiclient.authentication import InteractiveLoginAuthentication

[__init__ InteractiveLoginAuthentication](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-interactiveloginauthentication)
Create instance of Interactive Authentication.

__init__(self, tenant_id=None)
Arguments:

tenant_id string - Optional. Id of Power BI tenant where your report resides. If not specified, the default tenant will be used.
Returns:

object - Interactive authentication object. The interactive authentication object should be passed only to trusted code in your notebook.
Example:

# Initiate interactive login authentication with default client Id and Power BI scopes
auth = InteractiveLoginAuthentication(tenant_id) # tenant_id is an optional argument


[Power BI report embedding widget](https://github.com/microsoft/powerbi-jupyter/wiki#power-bi-report-embedding-widget)
The following section explains how to create a Power BI report embedding widget in Jupyter Notebook.


[Report class](https://github.com/microsoft/powerbi-jupyter/wiki#report-class)
Embed a Power BI report.

class Report(DOMWidget)

[Import Report](https://github.com/microsoft/powerbi-jupyter/wiki#import-report)
# Import Report class
from powerbiclient import Report


[__init__ Report](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-report)
Create an instance of a Power BI report. Provide a report ID for viewing or editing an existing report, or a dataset ID for creating a new report.

__init__(self, group_id, report_id=None, auth=None, view_mode=EmbedMode.VIEW.value, permissions=None, dataset_id=None, **kwargs)
Arguments:

group_id string - Optional. Id of Power BI Workspace where your report resides. If value is not provided, My workspace will be used.

report_id string - Optional. Id of Power BI report. Must be provided to view or edit an existing report.

auth object - Optional. We have 3 authentication options to embed a Power BI report:

Access token (string)
Authentication object (object) - instance of AuthenticationResult (DeviceCodeLoginAuthentication or InteractiveLoginAuthentication)
If not provided, Power BI user will be authenticated using Device Flow authentication
view_mode number - Optional. Mode for embedding Power BI report (VIEW: 0, EDIT: 1, CREATE: 2). To be provided if user wants to edit or create a report. (Default = VIEW)

permissions number - Optional. Permissions required while embedding report in EDIT mode. Ignored in VIEW or CREATE mode.

Values for permissions:

READWRITE - Users can view, edit, and save the report.
COPY - Users can save a copy of the report by using Save As.
ALL - Users can create, view, edit, save, and save a copy of the report.
dataset_id string - Optional. Create a new report using this dataset in the provided Power BI workspace. Must be provided to create a new report from an existing dataset if report_id is not provided.

Returns:

object - Report object
Examples:

# Instantiate report object with access token
report = Report(group_id=group_id, report_id=report_id, auth=access_token)

# Instantiate report object with authentication object (e.g DeviceCodeLoginAuthentication)
report = Report(group_id=group_id, report_id=report_id, auth=device_auth)

# Instantiate report object withouth auth (will trigger device flow authentication)
report = Report(group_id=group_id, report_id=report_id)

# Instantiate report object in EDIT mode
report_edit = Report(group_id=group_id, report_id=report_id, auth=auth, view_mode=models.EmbedMode.EDIT.value, permissions=models.Permissions.READWRITE.value)

# Instantiate report object in CREATE mode
report_create = Report(group_id=group_id, auth=auth, view_mode=models.EmbedMode.CREATE.value, dataset_id=dataset_id)


[set_access_token](https://github.com/microsoft/powerbi-jupyter/wiki#set_access_token)
Set a new access token for the report

set_access_token(access_token)
Arguments:

access_token string - report access token
Example:

# Set new access token to the embedded report
report.set_access_token(access_token)


[set_size](https://github.com/microsoft/powerbi-jupyter/wiki#set_size)
Set height and width of the report container in pixels

set_size(container_height, container_width)
Arguments:

container_height number - container height
container_width number - container width
Example:

# Set report container's height and width using report object
report.set_size(container_height, container_width)


[on](https://github.com/microsoft/powerbi-jupyter/wiki#on)
Register a callback to execute when the report emits the target event

on(event, callback)
Arguments:

event string - Name of Power BI event (supported events: 'loaded', 'rendered')
callback function - User defined function. Callback function is invoked with event details as parameter
Note: Currently supports only 'loaded' and 'rendered' report events

Example:

# Create a method to be executed on report 'loaded' event to print 'Report is loaded'
def loaded_callback(event_details):
  print('Report is loaded')

# Bind callback method with the report 'loaded' event
report.on('loaded', loaded_callback)


[off](https://github.com/microsoft/powerbi-jupyter/wiki#off)
Unregister a callback for a report event

off(event)
Arguments:

event string - Name of Power BI event (supported events: 'loaded', 'rendered')
Note: Currently supports only 'loaded' and 'rendered' report events

Example:

# Unsubscribe the report 'loaded' event
report.off('loaded')

The following functions are only available for reports embedded in VIEW or EDIT mode


[get_pages](https://github.com/microsoft/powerbi-jupyter/wiki#get_pages)
Get a list of the report's pages

get_pages()
Returns:

list - list of pages
Example:

# Get the list of pages from embedded report
pages = report.get_pages()


[visuals_on_page](https://github.com/microsoft/powerbi-jupyter/wiki#visuals_on_page)
Get visuals list of the given page of the report

visuals_on_page(page_name)
Arguments:

page_name string - Page name of the embedded report
Returns:

list - list of visuals
Example:

# Get the list of visuals on a page
visuals = report.visuals_on_page(page_name)


[export_visual_data](https://github.com/microsoft/powerbi-jupyter/wiki#export_visual_data)
Export the data of a given visual of the report

export_visual_data(page_name, visual_name, rows=None, export_data_type=models.ExportDataType.SUMMARIZED.value)
Arguments:

page_name string - Page name of the report's page containing the target visual
visual_name string - Visual's unique name
rows int, optional - Number of data rows to export (default - exports all rows)
export_data_type number, optional - Type of data to be exported (SUMMARIZED: 0, UNDERLYING: 1), Default = SUMMARIZED
Returns:

string - visual's exported data
Example:

# Get 50 rows of provided visual's summarized data
exported_data = report.export_visual_data(page_name, visual_name, rows=50, export_data_type=models.ExportDataType.SUMMARIZED.value)

# Get all rows of provided visual's summarized data
exported_data = report.export_visual_data(page_name, visual_name)


[get_filters](https://github.com/microsoft/powerbi-jupyter/wiki#get_filters)
Get a list of applied report level filters

get_filters()
Returns:

list - list of filters
Example:

# Get the list of filters applied on embedded report
filters = report.get_filters()


[update_filters](https://github.com/microsoft/powerbi-jupyter/wiki#update_filters)
Update report level filters in the embedded report: replaces an existing filter or adds it if it doesn't exist.

update_filters(filters)
Arguments:

filters [models.ReportLevelFilters] - List of report level filters
Example:

# Create a basic filter to filter the report with value "East" in column "Region" of table "Geo"
region_filter = {
  '$schema': "http://powerbi.com/product/schema#basic",
  'target': {
      'table': "Geo",
      'column': "Region"
  },
  'operator': "In",
  'values': ["East"]
}

# Apply the basic filter by passing it in a List of filters in update_filters() method
report.update_filters([region_filter])


[remove_filters](https://github.com/microsoft/powerbi-jupyter/wiki#remove_filters)
Remove all report level filters

remove_filters()
Example:

# Remove all the report level filters from the embedded report
report.remove_filters()


[get_bookmarks](https://github.com/microsoft/powerbi-jupyter/wiki#get_bookmarks)
Get a list of the report's bookmarks

get_bookmarks()
Returns:

list - list of bookmarks
Example:

# Get the list of report bookmarks, if any
bookmarks = report.get_bookmarks()


[set_bookmark](https://github.com/microsoft/powerbi-jupyter/wiki#set_bookmark)
Apply a bookmark by name on the report

set_bookmark(bookmark_name)
Arguments:

bookmark_name (string) : Bookmark Name

Example:

# Apply a bookmark on the embedded report using the bookmark's name
report.set_bookmark(bookmark_name)


[set_active_page](https://github.com/microsoft/powerbi-jupyter/wiki#set_active_page)
Set the input page as active

set_active_page(page_name)
Arguments:

page_name (string): name of the page you want to set as active

Example:

# Set the input page as active
report.set_active_page(page_name)


[Power BI quick visualization widget](https://github.com/microsoft/powerbi-jupyter/wiki#power-bi-quick-visualization-widget)
The following section explains how to create a Power BI quick visualization widget in Jupyter Notebook.


[QuickVisualize class](https://github.com/microsoft/powerbi-jupyter/wiki#quickvisualize-class)
Embed a Power BI quick visualization.

class QuickVisualize(DOMWidget)

[Import QuickVisualize](https://github.com/microsoft/powerbi-jupyter/wiki#import-quickvisualize)
# Import QuickVisualize class
from powerbiclient import QuickVisualize


[__init__ QuickVisualize](https://github.com/microsoft/powerbi-jupyter/wiki#__init__-quickvisualize)
Create an instance of Power BI quick visualization

__init__(self, dataset_create_config, auth=None, **kwargs)
Arguments:

dataset_create_config object: Required. A dict representing the data used to create the report, formatted as IDatasetCreateConfiguration (See: [Embed a quick report in a Power BI embedded analytics application](https://learn.microsoft.com/en-us/javascript/api/overview/powerbi/embed-quick-report#step-11---create-a-dataset-without-a-data-source))

auth string or object: Optional. We have 3 authentication options to embed Power BI quick visualization:

Access token (string)
Authentication object (object) - instance of AuthenticationResult (DeviceCodeLoginAuthentication or InteractiveLoginAuthentication)
If not provided, Power BI user will be authenticated using Device Flow authentication
Returns:

QuickVisualize: object
Examples:

# Instantiate quick visualization object with access token
qv = QuickVisualize(dataset_create_config=dataset_create_config, auth=access_token)

# Instantiate quick visualization object with authentication object (e.g DeviceCodeLoginAuthentication)
qv = QuickVisualize(dataset_create_config=dataset_create_config, auth=device_auth)

# Instantiate quick visualization object withouth auth (will trigger device flow authentication)
qv = QuickVisualize(dataset_create_config=dataset_create_config)

# Instantiate quick visualization object with pandas DataFrame
qv = QuickVisualize(get_dataset_config(df), auth=auth)


[set_access_token](https://github.com/microsoft/powerbi-jupyter/wiki#set_access_token-1)
Set an access token for the Power BI quick visualization

set_access_token(access_token)
Arguments:

access_token string
Example:

# Set a new access token to the Power BI quick visualization
qv.set_access_token(access_token)


[set_size](https://github.com/microsoft/powerbi-jupyter/wiki#set_size-1)
Set height and width of Power BI quick visualization in px

set_size(container_height, container_width)
Arguments:

container_height number - container height
container_width number - container width
Example:

# Set Power BI quick visualization container's height and width
qv.set_size(container_height, container_width)


[Get dataset create configuration](https://github.com/microsoft/powerbi-jupyter/wiki#get-dataset-create-configuration)
Utility method to get the dataset create configuration dict from a [pandas](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) or [spark](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/dataframe.html) DataFrame. To be used as input for instantiating a quick visualization object.

get_dataset_config(df, locale='en-US')
Arguments:

df object: Required. Pandas or Spark DataFrame instance
locale string: Optional. This value is used to evaluate the data and parse values of the given DataFrame. Supported locales can be found here: [supported locales](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c?redirectedfrom=MSDN)
Returns:

dataset_create_config: dict
Example:

from powerbiclient import get_dataset_config

# Create an example DataFrame using pandas
df = pd.DataFrame(data={'col1': [1, 2], 'col2': [3, 4]})

# Use the dataset_create_config dict to instantiate a quick visualization object
qv = QuickVisualize(get_dataset_config(df), auth=auth)


[on](https://github.com/microsoft/powerbi-jupyter/wiki#on-1)
Register a callback to execute when the Power BI quick visualization emits the target event

on(event, callback)
Arguments:

event string - Name of Power BI event (supported events: 'loaded', 'rendered', 'saved')
callback function - User defined function. Callback function is invoked with event details as parameter
Note: Currently supports only 'loaded' ,'rendered' and 'saved' events

Example:

# Create a method to be executed on Power BI quick visualization 'loaded' event
def loaded_callback(event_details):
  print('Quick visualize has loaded')

# Bind callback method with the Power BI quick visualization 'loaded' event
qv.on('loaded', loaded_callback)


[off](https://github.com/microsoft/powerbi-jupyter/wiki#off-1)
Unregister a callback for a Power BI quick visualization event

off(event)
Arguments:

event string - Name of Power BI event (supported events: 'loaded', 'rendered', 'saved')
Note: Currently supports only 'loaded' ,'rendered' and 'saved' events

Example:

# Unsubscribe the Power BI quick visualization 'loaded' event
qv.off('loaded')


[get_saved_report](https://github.com/microsoft/powerbi-jupyter/wiki#get_saved_report)
Retrieve the saved report associated with the Power BI quick visualization instance

get_saved_report()
Example:

# Returns the saved report associated with the Power BI quick visualization instance
report = qv.get_saved_report()

[Considerations and limitations](https://github.com/microsoft/powerbi-jupyter/wiki#considerations-and-limitations)
Embedding and creating Power BI content in Jupyter notebooks is not available in sovereign and government clouds.
When creating a Power BI report with the quick visualization widget, the following limitations apply to your data:
The table name can't be longer than 80 characters, and column names can't be longer than 512 characters.
Column names must be unique.