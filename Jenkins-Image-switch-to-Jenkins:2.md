Issue: 

Jenkins Image to use

Solution:

Jenkins 2 (== Jenkins 2.46)

Steps:

Two ways to do it.

First way:
1. Update Jenkins image in GUI to jenkins:2
2. Update YAML: remove image reference (set to '')

Second way:
1.) Edit YAML file and set Image reference and trigger
