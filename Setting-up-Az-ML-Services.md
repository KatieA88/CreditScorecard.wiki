Setting up per intructions online is easy bit

A few other things

Setting up users to collaborate can be done via the portal->workspace->IAM->Add role assignment

Setting up VS Code to connect, you should 
1. add the Az Machine Learning extension
2. if using local compute then add the config.json (which you get from the portal->workspace->Overview->Download config.json) and reference this in the workspace connection line.  Definitely not best practice but I've stored in the main folder.  @katieA88 - any thoughts on best practice for this?