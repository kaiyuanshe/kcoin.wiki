* chain code and integration
  * Cache!
  * history or transaction to avoid db and provide better query
  * i18n in chain code comments using placeholders
  * 增发kcoin/token
* Github integation
  * more events:
    * issue close event
    * issue open and tagged
    * pull request merged
  * Trigger chain code execution 
    * Asynchronous invoke
    * Guard thread/process to make sure it's committed in BCS
* 商城
* Project Import
  * Improve the project list and import procedure
    * need to list orgs/teams first and then list projects by org/team/user
    * also need paging of search on the UI
* Project List
  * header: highlight selected navigation item
  * Hover effect on project item
  * show title on each item
* Project detail
  * add other owner
  * List history transactions
    * New history query api in chain code by token symbol
    * Integration with Java api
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
  * error pages
  * Constants
  * cleanup server codes
    * health check api
* admin 
  * admin site
  * add other admin
* Deployment
  * scale up
  * CI/CD?
  * Separated prod server(s) with BCS servers
  * K8S
    * containerize the web(ruby)
    * containerize the server(java)
