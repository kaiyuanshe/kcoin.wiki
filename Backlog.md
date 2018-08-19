* Github integation
  * Add a new API to receive Github web hook events
  * DB design to save the events
    * Create unactivated users in case user accounts in the events not activated
  * Trigger chain code execution 
    * Call java api synchronous by now
    * Asynchronous invoke in future
    * Guard thread/process to make sure it's committed in BCS
* BCS integraion
  * issue that invoke API gets very slow after several calling
* Import Project
  * Import project very slow
  * Init total token amount
  * Init member token
    * Allow owner to specify while importing
    * Or allow to read the history from github
      * need design the algorythm
  * Send email to un-activated user
* Project detail
  * List history transactions
    * New history query api in chain code by token symbol
    * Integration with Java api
  * List all members
    * New query users api in chain code by token symbol
    * integration with java api
      * unactivated user should be shown distinctively
      * Show the real balance stored in Chain code, for both XToken and KToken
      * Cache for better performance?
        * Distributed cache
* New home page
  * Design
* User's home page
  * Design
* Deployment
  * CI/CD?
  * Separated prod server(s) with BCS servers
  * K8S
    * containerize the web(ruby)
    * containerize the server(java)
