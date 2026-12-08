URL Shortener - DevOps Final Project

Project Overview

This project deploys a Node.js URL shortener application using Docker and Ansible on a Google Cloud virtual machine.

The application allows users to submit a URL and receive a shortened link. Users can then visit the shortened link to be redirected to the original URL.

Technologies Used

Node.js

Docker

Ansible

Google Cloud

Git and GitHub

1. Build and Run the Docker Container

The Dockerfile builds the Node.js application into a Docker image. It installs the required dependencies, copies the application files, exposes port 3000, and starts the application.

Build the Docker image:

docker build -t url-shortener .

Run the Docker container:

docker run -d --name url-shortener -p 3000:3000 url-shortener

Check that the container is running:

docker ps

The application runs on port 3000.

2. Configure the Ansible Inventory

The inventory.ini file tells Ansible how to connect to the Google Cloud virtual machine.

Example inventory configuration:

[webservers]
google-vm ansible_host=YOUR_VM_IP ansible_user=YOUR_USERNAME ansible_ssh_private_key_file=YOUR_SSH_KEY_PATH

[webservers:vars]
ansible_python_interpreter=/usr/bin/python3
github_repo=YOUR_GITHUB_REPOSITORY_URL
base_url=http://YOUR_VM_IP:3000

Replace the example values with the virtual machine's IP address, SSH username, SSH private key path, and GitHub repository URL.

The SSH private key must remain private and should never be uploaded to GitHub.

Required Ansible Collections

The playbook uses built-in Ansible modules:

ansible.builtin.apt

ansible.builtin.service

ansible.builtin.git

ansible.builtin.command

These modules are included with Ansible, so no additional collections are required.

Test the connection to the virtual machine:

ansible webservers -i inventory.ini -m ping

A successful connection returns pong.

3. Execute the Ansible Playbook

The deploy.yml playbook automates the application deployment.

It performs these tasks:

Updates the server's package information.

Installs Docker and Git.

Starts and enables the Docker service.

Clones or updates the GitHub repository.

Builds the Docker image.

Removes the previous application container.

Starts the application container with port 3000 exposed.

Run the playbook from the project directory:

ansible-playbook -i inventory.ini deploy.yml

A successful deployment should show failed=0 in the play recap.

4. Verify the Deployed Application Using curl

The following commands were run on the virtual machine to verify the application.

Test 1: Homepage

curl -i http://localhost:3000/

Expected result: HTTP/1.1 200 OK and the application HTML page.

Test 2: Create a Short URL

curl -i -X POST http://localhost:3000/api/shorten -H "Content-Type: application/json" -d '{"url":"https://example.com"}'

Expected result: HTTP/1.1 201 Created and a shortened URL.

Test 3: Submit the Same URL Again

Run the same POST command again.

Expected result: HTTP/1.1 200 OK and the same shortened URL.

Test 4: Test the Redirect

Replace SHORT_ID with the ID returned from the first POST request.

curl -i http://localhost:3000/SHORT_ID

Expected result: HTTP/1.1 302 Found with a Location header pointing to the original URL.

Test 5: Submit an Invalid URL

curl -i -X POST http://localhost:3000/api/shorten -H "Content-Type: application/json" -d '{"url":"not-a-valid-url"}'

Expected result: HTTP/1.1 400 Bad Request.

All five required curl tests completed successfully.

Deployment Address

The application was deployed to a Google Cloud virtual machine.

http://35.232.43.41:3000/

AI Usage

AI assistance was used to help with troubleshooting during deployment.

The suggested changes were reviewed and tested. The application was deployed and verified using the required curl commands.

Conclusion

This project demonstrates how to build and run a Docker container, configure Ansible to connect to a remote virtual machine, automate deployment, and verify a deployed Node.js application using curl.

The deployment completed successfully, and all five required application tests passed.


