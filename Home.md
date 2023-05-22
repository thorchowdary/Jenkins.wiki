`Welcome to the Jenkins Wiki!`

`CICD(Continous integration and continuous delivery)`
`---------------------------------------------------`
`**CI flow:**`
    `developer develops the code -->pushed to SCM(source code management)(Github)--devops guy took that code from scm and made a packages(zip,tgz,war   etc...) and stored in artifactory(s3)`
    
    `when we make the package and uploading to artifactory:`
    `--------------------------------------------------------`
    `do append the $BUILD_NUMBER to the file because if something happens to the new package after deploying in the server we revert back to the working/previous package which is there satisfactory.\`
        `ex:`
            `filename_$BUILD_NUMBER.zip`
            `echo $BUILD_NUMBER`

`**CD flow:**`
    `took/downloaded the respective package from s3 and unzipped it and deployed it into respective servers`

`example:`
    `* 1. apache(httpd)---/var/www/html`
    `* 2. nginx---- /usr/share/nginx/html`
    `* 3. apache-tomcat ---- apache-tomcat-version/webapps/`

`jenkins setup:`
`-----------------`
`* 1. java should be there`
`* 2. Preferred is the c-series instance type`

``Jenkins home: /var/lib/Jenkins``
`you can see all the jobs at Jenkin's home`

`check locally:/var/lib/jenkins/workspace/jobname`

`stages in Jenkins:`
`-----------------`
`* 1.source code management(SCM):`
    `a. will provide the GitHub URL(https/ssh)`
    `b. branch which branch code should it take`
    `c. credentials(if we go with ssh we will copy Jenkins user ssh public key to the GitHub so no need any credentials also)`
        `--->to test the connection`
            `1. ssh -v git@github.com --ssh in debug mode`
            `2. ssh -T git@github.com ---to test ssh connection`

`* 2.Build Triggers(we can define when job should trigger)`
    `in this stage, we can choose like`
        `a.Trigger builds remotely (e.g., from scripts)`
        `b.Build after other projects are built`
        `c.Build periodically`
            `1. we can schedule jobs to run at particular time intervals(cron job)`
        `d.GitHub hook trigger for GITScm polling`
            `will make a connection in GitHub web-hooks`
            `with this whenever we made a commit to our branch the build will trigger`
            `steps:`
                `add Jenkins url by appending with "/github-webhook/"`
                `example: `
                    `http://jenkins-lb-557324460.ap-south-1.elb.amazonaws.com/github-webhook/`

        `e.Poll SCM`
            `this one keeps checking for a given interval of time is there any commit happened`
            `to the repo id yes it will build the job`
                `cron tab:`
                `--------`
                    `min hour date month day_of_week, command`
                    `1    *    *    * --->every min `
`* 3. Build Steps `
    `in this we can write the shell scripts, to tell what job should do when we build it `

`* 4. Post-build Actions `
    `we can define like `
        `1. build other projects if the build is stable `
        `2. sending an email`
        `3. delete the workspace when the build is done`

`* We can increase the build executers status`
    `manage Jenkins--configure system---# of executors(change the value here)`

`plugins used in Jenkins:`
`---------------------------`
`* 1. job configuration history plugin: `
    `Job history plugin for Jenkins, like who created and if someone deleted who deleted it and what jobs did they build all kinds of history will be there   if we add this plugin to Jenkins`

`* 2. safe restart`
    `whenever we do restart, all the jobs which are running will be exited, so in order not to lose the jobs which are running we use "safe restart" This    will make sure to keep hold of running jobs in Jenkins`

`* 3. maven blue ocean:`
    `helps in the visualization of jobs and their status`

`* 4. Build Pipeline Plugin:`
    `With the build pipeline plugin, you can create a pipeline view of incoming and outgoing jobs, and create triggers that require manual intervention.`

`* 5. Amazon ec2-agent plugin:`
    `automatically the instance will get created when the job is triggered/build`

`* 6. thin backup`

`* 7. convert_to_pipeline`
    `it will convert a freestyle job to a pipeline job`

`backup of Jenkins:`
`------------------`
`go to this path /var/lib/Jenkins`
`and do:`
`------`
``tar -cvzf jenkins.tgz /var/lib/jenkins``
``aws s3 cp jenkins.tgz s3://bucketName/``

`upstream and downstream:`
`------------------------`
`suppose we have two jobs job1 and job2 we have configured in such a way that job2 has to be build if job1 got success`
    `--> Building job1 is "upstream"`
    `--> building job2 after building job1 is "downstream"`

`master slave in Jenkins:`
`------------------------`
`we go with this approach to reduce the load on Jenkins master `
`slave/agents/nodes/runners`

`**** Slave is another ec2`

`steps to configure master-slave:`
`---------------------------------`
`Dashboard---manage jenkins----manage nodes & clouds--create node`

`Launch method`
    `- launch agents via ssh`
        `Host---private IP address of ec2(to get that use command hostname -i)`
    `- Credentials`
        `add credentials`
            `1. kind -- ssh username with the private key`
            `2  ID can be any name`
            `3. Description -- brief about the credentials`
            `4. Username -- how you want to create this agent`
                `ex: root,ec2-user, etc.`
                    `a. create ssh keys using the ssh-keygen command`
                        `if you create ssh keys as root users use the same user in the username as well`
                        `copy the private key in the "private key field" and save it`

            `*** Now in ec2 the place where you did ssh-keygen and copied the private key in the private key field also copy the public key in authorized keys then on ssh connection will be successful`


`* we configure the master in such a way that the jobs creation is done in the master but the execution is     given to the slave`
`* we will divide the slaves based on application-language`
`* if java application then java-agent all jobs related to java it will be directed to the java-agent/slave`
`no need to install Jenkins in  again in Slave just required application-supported packages have to be downloaded`

`example:`
    `java, git, maven, AWS CLI in java agent`
    `git, python etc.. in python agent`

`*** 1 master can have more slaves there is no limit**`

`tools in Jenkins:`
`-----------------`
`* maven maven_home /opt/maven`
`* java java_home /opt/java`
`* solar cube ----> We need to add a plugin `
`* nexus`

`we can configure tools like in maven, and jave at "Global tool configuration" or we can install manually and map to that`

`* we can multiple Jave versions in one project it will be helpful if one project uses java10 and another project uses java11 we can use that`

``hostname -i `--> to get the IP address`

`jenkins pipeline:`
`-----------------`
`* instead of GUI we are writing Jenkins file(pipeline)`
  `we map the same Jenkins file while creating the pipeline as well`
`* we are going with pipeline because we will follow the *GITOPS* thing it means don't do anything manually with SCM because we can track the actions like who did that/deleted/modified and also it is easy to create ci-cd with pipeline just we need to map the Jenkins file to the job if there is no pipeline thing all the time we need to do it manually it will take time if one environment one project it is fine what if we go with 100,1000's.`

`keywords:`
`--------`
`pipeline, agent, params, environment, stages, stage, when, script(sh), etc.....`

`**two types of pipeline**`
`* 1.scripted pipeline -- initial -- node {} -- programmatic way`
`* 2.declarative pipeline -- advanced --- pipeline{} --shell script`
    
    `--> The above two follow Groovy language`

`groovy --- Jenkins`
`* Shell script converts to groovy language `

`declarative pipeline syntax:`
`---------------------------`
``pipeline {``
    ``agent any``
    ``stages {``
        ``stage('Hello1') {``
            ``steps {``
                ``echo 'Hello World'`
            ``}``
        ``}``
        ``stage('Hello2') {``
            ``steps {``
                ``echo 'Hello World2'``
            ``}``
        ``}``
    ``}``
``}``

`* we can have multi stages`



``sudo su - jenkins -- to switch to Jenkins user``
``ssh -v git@github.com --ssh in debug mode'`
``ssh -T git@github.com ---to test ssh connection``

