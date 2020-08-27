Install Terraform on Centos

* sudo yum install -y yum-utils
* sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
* sudo yum -y install terraform
* terraform -help
* terraform -help plan


Install CLI
* curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
* unzip awscliv2.zip
* sudo ./aws/install
* aws --version

Install Docker

https://docs.docker.com/engine/install/centos/

Samples codes

https://github.com/arjunachari12/Terraform-Crash-Course
https://github.com/arjunachari12/terraform-course
https://github.com/arjunachari12/terraform-guides
https://github.com/arjunachari12/ansible-terraform


* sudo yum install -y yum-utils
* sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
Sudo -i
* sudo yum install docker-ce docker-ce-cli containerd.io
* sudo systemctl start docker
* sudo docker run hello-world


