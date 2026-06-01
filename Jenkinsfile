@Library('shared-lib-demo') _

def configMap = [
    project : "roboshop",
    component : "catalogue"
]

if(env.BRANCH_NAME == "main"){
    EKSMainPipeline(configMap)
}
else{
    nodeJSEKSPipeline(configMap)
}