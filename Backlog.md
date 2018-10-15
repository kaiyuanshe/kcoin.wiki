* chain code
  * history or transaction to avoid db and provide better query
  * i18n in chain code comments using placeholders
  * 增发kcoin/token
* Github integation
  * issue close event
  * Trigger chain code execution 
    * Asynchronous invoke
    * Guard thread/process to make sure it's committed in BCS
* 商城
* Project Import
  * Improve the project list and import procedure
    * need to list orgs/teams first and then list projects by org/team/user
    * also need paging of search on the UI
* Project detail
  * add other owner
  * total supply api and integration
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
* Design
  * New home page
  * footer
  * admin console
* Auth
  * User should login automatically after joined kcoin. Currently need to login again
  * user binding. If user registered and then login with github(forced or binding) with another email, the two user should be considered as one. Might need to remove clear user info
* User
  * registered user should be able to bind their social accounts like github.
    * **What if the email doesn't match**?
  * email management: add email, remove email, verify email, set email primary
* Email delivery service like sendGrid
* infrastucture
  * header: highlight selected navigation item
  * error pages
  * Constants
  * cleanup server codes
    * health check api
* admin 
  * admin site
  * add other admin
* Deployment
  * setup logrotate
  * scale up
  * CI/CD?
  * Separated prod server(s) with BCS servers
  * K8S
    * containerize the web(ruby)
    * containerize the server(java)
