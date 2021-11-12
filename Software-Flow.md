This section will trace through the main sections of a single WEB-MPC session (from creating the session to obtaining the final result). It will also note the locations of files and functions that are otherwise difficult to find while doing a standard trace.

In a single session, the JIFF portion of the WEB-MPC software will go through three main workflows: initialization, sharing, and opening. This corresponds roughly to the client-side flows of creating a session as an analyst, submitting data as participants, and unmasking the results as an analyst again.

# Initialization
### WEB-MPC side:
* Client hits **"Generate session"** in the UI
* Client-side code generates a public key for this session
* Client-side code makes a POST request including public key to WEB-MPC server at /create_session
* Server-side code accepts the POST request and calls createSession() 
* `createSession()`
    * Creates a session ID and password for the session and inserts in entry into the DB for this session with the password, ID, and public key
    * Calls `initializeSession()` on the server's JIFFWrapper object
    * Returns the session ID, password, and cohort mapping of the session back to the client

### JIFF server side:
* `initializeParty()` handler:
    * Performs some checks on the party_id provided, making sure it is valid (i.e. not 's1' unless appropriate)
    * Calls the `beforeInitialization()` hook which is overwritten in the WEB-MPC code
        * The WEB-MPC version will authenticate the analyst differently from a submitting party, and it will not authenticate the server at all
    * If the party_id has been seen before (e.g. on resubmission), this function will call the `onInitializeUsedId()` hook, also overwritten in WEB-MPC
        * WEB-MPC allows any ID to be reused as long as it has a valid `userkey` for this session; the `userkey` would have been checked in `beforeInitialization()`
    * Reserves the party_id, calls the JIFFServer's `initComputation()` function, and stores the public key of the analyst
    * Calls the `afterInitialization()` hook (WEB-MPC does not have one defined so nothing will happen here)
    * Returns a success message to the WEB-MPC server
* `initComputation()`:
    * Initializes maps that maintain the state of a computation
    * Maps (all keyed by `computation_id`): clientIds, maxCount, freeParties, keys

# Sharing
### WEB-MPC side:
* A submitter goes to their submission link, enters their data (either by uploading a file or by entering data manually), and clicks **"Submit"**
* Client-side code does some preprocessing on the data, making sure it is in the right order according to the table template for whichever deployment
* Client-side code initializes a JIFF client instance for this submitter with overwritten crypto hooks (found in /client/app/controllers/jiffController.js) and the BigNumber and JIFF-Restful extensions applied
* Client-side code calls `wait_for()` function of JIFF client which will wait until the public keys of the analyst and the server are known to the client, and then in the callback of `wait_for()` the JIFF client will share its values to the analyst and the server. Then the JIFF client will disconnect.

### JIFF client side:
#### Initialization

* Several class variables are initialized here, but the main point is the connection to the server
* It is also important to note that much of the socket functionality is overwritten in the JIFF client restful extension file
* As part of initialization, the JIFF client calls `connect()` which is overwritten in the JIFF-Restful extension
    * The restful `connect()` will set a field in the restful client's socket mailbox object called "initialization" to the message from the WEB-MPC client and then wait for restPoll() to be called (based on the pollInterval value passed as an option) to make a POST request to the JIFF server
    * The initialization message should contain the current submitter's user key and cohort which were passed by the WEB-MPC client when creating the JIFF client instance

#### Sending shares

* Sending shares is done in jiff/client/protocols/shamir/share.js. (There are technically some steps that are overwritten in the JIFF client BigNumber extension file, but the majority is the same as the base `jiff_share()` function)
* The first half of the function deals with sending shares to the correct receivers.
    * In the case of WEB-MPC, the only receivers are the analyst and the server (parties 1 and s1)
    * After some validation of the parameters, the function creates an operation ID to represent this share, who it came from, and where it is going
    * Then it creates shares based on this submitters secret value and creates a share message of the form 
    ```json
        {"party_id":"<receiver's party_id>", "share": "<the shares for this receiver>", "op_id": "<the operation ID>" }
    ```
    * This share message is emitted to the server once for the analyst's shares and once for the server's shares

* The second half of the function deals with preparing to receive shares (this half is actually only applicable to the analyst and the server's internal client instance)
    * An empty result object is initialized to hold all the shares (regardless of whether they hold values or promises)
    * An dictionary of `Deferred` objects is set up to wait on shares from other parties
    * The promise of each `Deferred` is given a callback such that once the `Deferred` is resolved, it will be deleted from the dictionary
    * A share is created with this promise as the value; the `SecretShare` class has a handler for how to set the value of the share when the promise is resolved
    * Each share is added to the result object
    * The result object is returned to whatever client called `share()`
    * NOTE: the function handles the case that there were `Deferred` objects already made for particular parties' shares. Since `Deferred` promise callbacks get called even if they are created after the `Deferred` is resolved, this is not a problem. This should make more sense after reading the section on **"Receiving shares"**

#### Receiving shares
* When receiving shares as a client, the first step is to receive a "share" message emitted from the server, which contains the share value, the sender's party_id, and the operation ID
* On receiving a "share" message, the client calls the `receive_share()` handler in jiff/lib/client/handlers/sharing.js
* `receive_share()` will decrypt the share if it is called by the analyst
* Then, the function checks if we have already made a `Deferred` object for this specific sender's share for this computation (i.e. what we set up in the `jiff_share()` function before)
* If there isn't a `Deferred` set up, one is created, and then the `Deferred` (whether it was created now or before) is resolved with the value of the share.
* Resolving the `Deferred` should either set off the callbacks mentioned in the previous section or make it so that if the client calls `share()` after receiving shares in this step, the callbacks will be called immediately after defining them

### JIFF server side
#### Initialization

* Because we are dealing with a JIFF-Restful extension server (not a regular base class server), the initialization request from a restful client instance will be accepted at the "poll" endpoint in the JIFF server restful extension file
* This poll endpoint handles all communication from restful clients, and calls the appropriate handler based on the label of the message of the request
* In the case of initialization, the handler is the `initializeParty()` handler that was covered in the "[Initialization](https://github.com/multiparty/web-mpc/wiki/Software-Flow#initialization)" section above, but this time it is for a submitter so the party_id is null

#### Sharing

* The server plays the "middle man" in the sharing process. It listens for "share" messages from clients and handles them accordingly.  These share messages will contain the share value, the party_id of the receiver, and the operation ID
* On receiving a "share" message from a client, the server calls its share handler
* The share handler calls the `beforeOperation()` and `afterOperation()` hooks (again, these are overwritten in WEB-MPC, please check the server/jiff/auth.js file). 
* Then it changes the party_id field in the "share" message to that of the sender instead of the receiver and "safe_emits" the message to the appropriate client.
* The `safe_emit()` function handles messages meant for other clients differently from messages meant for the server
    * Shares for other clients
        * The message gets stored in the mailbox; NOTE: mailbox hooks are overwritten in WEB-MPC to work with the database instead of the internal objects/dictionaries/etc.
        * The message gets emitted to the correct client to receive
    * Shares for the server
        * The message gets stored in the mailbox (again, the mailbox hook overwrites means the message is written to the database)
        * If the server's client instance is not created, the message is not passed along to it
        * If the server's client instance is created, the client receives it through its internal socket object
        * NOTE: in WEB-MPC the server doesn't create a client instance until the session has been stopped by the analyst. Once the client instance has been created, it receives the server's entire mailbox at once, which ensures that the instance has the most up-to-date shares for every party

# Opening
### WEB-MPC side:

On the WEB-MPC side, the server will begin the opening process as soon as the analyst stops the session, while the analyst will do their part of the opening process once they upload their private key into the unmask view.
* The analyst clicks **“Stop Session”** in their manage view
* Client-side code makes a POST request to the WEB-MPC server to change the session status, which will trigger the JIFFWrapper’s server instance to begin the server’s portion of the computation
* The analyst uploads their private key to the unmask view
* Client-side code does the analyst’s portion of the computation and returns the final aggregate results in 2 .csv files (averages and standard deviations) and a json file (usability)

### JIFF client side:
#### Sending opens

* Sending opened shares is done in jiff/client/protocols/shamir/open.js. (There are technically some steps that are overwritten in the JIFF client BigNumber extension file, but the majority is the same as the base `jiff_open()` function) 
* The first half of the function deals with sending opened shares to the correct receivers
    * In the case of WEB-MPC, the only receiver is the analyst (party 1)
    * After some validation of the parameters, the function creates an operation ID. This is different from the operation ID to represent the open action, the receivers of the open, and the holders of the particular share being opened
    * Then, it refreshes the share and attaches a callback to the promise of the share such that when the share value is resolved, it gets broadcasted to the correct parties
    * In the broadcast step, and “open” message is emitted to all receivers who are not the current party and is simply “received” by the current party if it is a receiver (i.e. when the analyst is opening their own shares)
* The second half of the function deals with preparing to receive opens
    * A single `Deferred` object is created to wait on all the shares of a particular value before reconstructing the value
    * The threshold of the number of shares required before opening as well as the total number of existing shares of the value are stored
    * The promise of the `Deferred` object is given a callback that checks for whether there are enough shares to reconstruct the value, then reconstructs it and send it back
    * The function returns the `.then()` that assigned the above callback

#### Receiving opens

* When receiving opens as a client, the first step is to receive an “open” message emitted from the server, which contains the share value, the sender's party_id, the prime number used for reconstructing, and the operation ID 
* On receiving an “open” message, the client calls the `receive_open()` handler in jiff/lib/client/handlers/sharing.js 
* `receive_open()` will decrypt the share if it is called by the analyst 
* Then, the function checks if we have already made a `Deferred` object for this operation (meaning for this entire value, not just this one sender’s share) for this computation (i.e. what we set up in the `jiff_open()` function before) 
* If there isn't a `Deferred` set up, one is created, and then if we have received enough shares to open the value, the `Deferred` is resolved. 
* Resolving the `Deferred` should either set off the callback mentioned in the previous section or make it so that if the client calls `open()` after receiving opens in this step, the callback will be called immediately after defining it

### JIFF server side

* The server plays the "middle man" in the opening process. It listens for “open” messages from clients and handles them accordingly.  These open messages will contain the share value, the party_id of the receiver, the prime number used for reconstructing, and the operation ID 
* On receiving an “open” message from a client, the server calls its open handler 
* The open handler calls the `beforeOperation()` and `afterOperation()` hooks (again, these are overwritten in WEB-MPC, please check the server/jiff/auth.js file).  
* Then it changes the party_id field in the “open” message to that of the sender instead of the receiver and "safe_emits" the message to the appropriate client. 
* The `safe_emit()` function handles messages meant for other clients differently from messages meant for the server
* Opens for other clients 
    * The message gets stored in the mailbox; NOTE: mailbox hooks are overwritten in WEB-MPC to work with the database instead of the internal objects/dictionaries/etc. 
    * The message gets emitted to the correct client  to receive
* Opens for the server 
    * The message gets stored in the mailbox (again, the mailbox hook overwrites means the message is written to the database) 
    * If the server's client instance is not created, the message is not passed along to it (though at the point of opening, the server’s client instance should already exist) 
    * If the server's client instance is created, the client receives it through its internal socket object

# Things to keep in mind
### Resubmission

* Because the JIFF server's mailbox hooks are overwritten in WEB-MPC to work with a database, resubmission works much the same as regular submission
* A submission is identified by its submitter's participant ID
* When the server receives a "share" message from the same client, nothing different happens - the server still stores the message in the database just like it would for a normal submission
* However, the messages that are stored in the mailbox collection of the database are keyed on a unique ID which is created by combining the session ID, the party_id of the sender, the party_id of the receiver, and the operation ID. These fields remain the same for a resubmitting client, so this client's previous share is also stored under the same ID in the database. Because the database entry IDs are the same, the entry simply gets overwritten with the new share value and the mailbox is always up-to-date with the latest shares from each party.
* Because the server only sends its client the mailbox contents when the analyst is sure that everyone has submitted, the server should have the latest shares from every party even if some number of them resubmitted.





