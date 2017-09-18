Issue:

Need to archive test results or other files

Solution:

Add an archive stage to your pipeline.
Example:

stage "Archive build output"
    
    // Archive the build output artifacts.
    archiveArtifacts artifacts: 'build/reports'