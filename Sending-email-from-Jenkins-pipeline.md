Issue:

Need to send an email once deployment occurred to group.

Solution:

1.) 

Configure email server in JENKINS - Manage Jenkins - Configure System - Email Notification: Set server to apps.smtp.gov.bc.ca

2.)

Add following cmds to your pipeline

`  mail (to: 'someone@myemail.com',
         subject: "FYI: Job '${env.JOB_NAME}' (${env.BUILD_NUMBER}) deployed to test",
         body: "See ${env.BUILD_URL} for details. ");`

