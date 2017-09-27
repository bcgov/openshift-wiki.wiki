Issue:

BDD validation process fails with "Cannot find jquery" 

Verification:

`oc rsh <jenkins-pipeline-pod>`

`run the BDD test locally (gradlew --stacktrace --debug phantomJSTest`
 
Solution:

If verification step works swith the BDD stage to run on master node.

Example:

`node('master') {`

	`stage('validation') {`

        `dir('navunit') {`

            `sh './gradlew --debug --stacktrace phantomJsTest'`

        `}`

    `}`

`}`