* chain code
  * history or transaction to avoid db and provide better query
  * i18n in chain code comments using placeholders
* Github integation
  * issue close event
  * Trigger chain code execution 
    * Asynchronous invoke
    * Guard thread/process to make sure it's committed in BCS
* KCoin
  * 增发
* 商城？门票兑换
* 支持开源年度调查
  * 所有参与调查的人，会留下一个邮箱。等到KCoin平台的早期版本上线正式运行，就给他们发邮件。所有凭借邮件注册并登录KCoin平台的人，就可以在他的账户里，收到10个KCoin。另外，关于KCoin的价值，我想基本上是1个KCoin等于1元钱。所以，将来如果推出开源年会的门票，价格假设是99元，那就相当于参加调查的人，门票打9折。如果他们还有其他的参与开源社的开源项目的行为，可以进一步减免
* Import Project
  * Improve the project list and import procedure
    * need to list orgs/teams first and then list projects by org/team/user
    * also need paging of search on the UI
  * Init total token amount
  * Init member token
    * Allow owner to specify while importing
    * Or allow to read the history from github
      * need design the algorythm
  * Send email to un-activated user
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
* User
  * login page redirect url
  * home page implementation
  * registered user should be able to bind their social accounts like github.
    * **What if the email doesn't match**?
  * admin management
  * email management: add email, remove email, verify email, set email primary
* Email delivery service like sendGrid
* infrastucture
  * error pages
  * Constants
  * cleanup server codes
    * health check api
* admin 
  * admin controller
  * admin site
* Deployment
  * setup logrotate
  * scale up
  * CI/CD?
  * Separated prod server(s) with BCS servers
  * K8S
    * containerize the web(ruby)
    * containerize the server(java)
