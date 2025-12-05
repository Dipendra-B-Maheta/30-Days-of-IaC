# Day 1 : Intro to IAC

1. What is Infra as a code ? 
- Translate code into infra
- with the help of code we can create infrastructure in cloud
- There are diff tools
    - Terraform
    - Pulumi
    - Cloud native tools or vendor locking tool
        - Azure ARM/Biceps (Azure)
        - AWS Cloudformation, AWS CDK, SAM
        - Deployment Manager, Config Controller/Connector
    
    ![image.png]()
    

1. Why we need IAC ? 
- we can simply login into console for creating services or resource provisioning then why we’re using
- for creating one simple 3 tier arch, it takes nearly 2 hours for one infra provisioning

![image.png](Day%201%20Intro%20to%20IAC/image%201.png)

![image.png](Day%201%20Intro%20to%20IAC/image%202.png)

- at enterprise level there are multiple environment for different different use cases and each and every infra takes upto 12 hours per app so infra team is only deploying resources via gui
- organization don’t run on single application, they run multiple apps so there will be lots of sub environments for app.

![image.png](Day%201%20Intro%20to%20IAC/image%203.png)

1. Challenges ? 
- Infra team spending lots of time for provisioning infra
- till time infra team provisioning resources dev or test team sits ideal so productivity hours are reducing and overall burden on infra team
- more people for managing and provisioning infra so cost is high for infra people
- cost wise as well it’s not good as they are destroying resources for cost reduction but it takes lots of time to resources provisioning
- there are chances of human error as different different team members are provisioning resources, it takes lots of time to mitigate task. chance that if some one miss any security then it could be a big issue
- As there are different team members working chances are infra is not consistent

![image.png](Day%201%20Intro%20to%20IAC/image%204.png)

1. How terraform helps ? 

![image.png](Day%201%20Intro%20to%20IAC/image%205.png)

- Devops team write terraform configuration file and with help of automation infra provisioning happen
- if we don’t need environment, with help with terraform we can destroy easily. same script to create and destroy
- as we’re using one file environment is consistent
- Write once and deploy as many as many time, work on dry principle
- we can track changes what changes performed by whom, version control
- life becomes easy for all people, they can focus what truly matters

![image.png](Day%201%20Intro%20to%20IAC/image%206.png)

- Hashicorp created language for terraform, it’s called HCL Language and extension is .tf
- DevOps eng writes files >
- terraform init : Initialize the working directory
- Tterraform validate : Validate the configuration files
- terraform plan : plan the changes, dry run terraform command, whatever we wrote in file we can see in output that 10 vpcs will be created and so on
- terraform apply : actually apply changes, create environment
- terraform destroy : delete all the infra that is mentioned in file, if no specifically resource mentioned then it will delete all infra
- it interacts with aws apis for creation of infra mentioned in file