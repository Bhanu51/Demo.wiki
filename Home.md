Install java 👍 
sudo apt update
sudo apt install openjdk-8-jdk

Add the Jenkins Debian repository 👍 
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'

Install Jenkins 👍 
sudo apt update
sudo apt install jenkins
systemctl status jenkins

Adjusting Firewall 👍 
If you are installing Jenkins on a remote Ubuntu server that is protected by a firewall you’ll need to open port 8080. Assuming you are using UFW to manage your firewall, you can open the port with the following command:
sudo ufw allow 8080
sudo ufw status

Setting Up Jenkins 👍 
To set up your new Jenkins installation, open your browser, type your domain or IP address followed by port 8080, http://your_ip_or_domain:8080 and screen similar to the following will be displayed:
sudo cat /var/lib/jenkins/secrets/initialAdminPassword





