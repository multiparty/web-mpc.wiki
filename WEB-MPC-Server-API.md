Below are the API routes exposed in the WEB-MPC server. Typically, a user should not need to access these endpoints manually. The tables below  describe each endpoint and how it is used in the WEB-MPC process.

**Session creation and query routes:**
|Route|Description|
|-----|-----------|
|/create_session | <ul><li>Creates a new computation session using the public key generated on the client-side and gives it a session ID and password</li><li>Initializes a JIFF computation for this session using the `JIFFWrapper`</li></ul> |
|/sessioninfo | <ul><li>must be authenticated with a user key</li><li>Gets the session info based on session ID and password</li><li>Only sends back the `title` and `description` fields</li></ul> |
|/get_cohorts | <ul><li>Gets the session info based on session ID and password</li><li>Only sends back the `cohort_mapping` field</li></ul> |


**Session status and history routes:**
|Route|Description|
|-----|-----------|
|/fetch_status | <ul><li>Gets the session status (one of ‘START’, ‘STOP’, or ‘PAUSE’) and sends back to client</li></ul> |
|/change_status | <ul><li>must be authenticated with a password</li><li>Sets the status to one of ‘START’, ‘STOP’, or ‘PAUSE’</li><li>If changing to ‘STOP’, starts the computation on the JIFF server side</li></ul> |
|/get_history | <ul><li>Gets the submission history</li><li>Only sends the most recent submission per participant</li></ul> |


**Routes to generate and query client urls / user keys / participation code**

NOTE: All of the following routes must be authenticated with a password
|Route|Description|
|-----|-----------|
|/add_cohort | <ul><li>Creates a new cohort name, no duplicates</li><li>Can only be called if the session is in ‘PAUSE’</li></ul> |
|/get_cohorts_manage | <ul><li>Same as `/get_cohorts` but with Analyst authentication via password</li></ul> |
|/generate_client_urls | <ul><li>Creates unique URLs for participants</li><li>Checks to make sure you do not exceed the max number of participants (configurable)</li></ul> |
|/get_client_urls | <ul><li>Gets all generated client URLs</li></ul>|
