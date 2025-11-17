0. Env-Datei kopieren und anpassen, allowed host anpassen

1. login (./azure_iaac/az_login.zsh)
2. build env ( ./azure_iaac/setup_deploy_cac_prod_azure.zsh)
3. git pull origin main --rebase
4. rename yaml workflow file in .gitflow (check all paramters)
5. save secrets in github
6. set firewall rule in azure for db server
7. use script to test db connection
8. Run Create_a.. and store value in GIT under AZURE_CREDENTIALS