# Cloud Providers

Note: All of these services provide free accounts with some limitations that are sufficient for testing this project. You do however need a credit card to sign up.
Google Cloud Platform

[Google Cloud Platform](https://cloud.google.com/) provides a free trial worth $300 for the first 60 days after you create a new account. Create a new project and enable Google Compute Engine API for the project. In the appropriate *-server.json file replace the value for project_id with the project ID of the new project you created earlier. It is currently set to "devops-intro-project", but it has to be replaced with your own project ID.

You will also have to create secret keys for use with Packer. Documentation can be found on the [Packer Docs for Google Compute Engine](https://www.packer.io/docs/builders/googlecompute.html); see the subsection "Running Without A Compute Engine Service Account". Rename the downloaded json file to "account.json" and place it in the `packer-templates` directory.

To build the image use a command in the following format:

`packer build -only=googlecompute <server-name>.json`

For example, `packer build -only=googlecompute application-server.json` will build an image using the configuration specified in the `application-server.json` file in the `packer-templates` directory.

You can find the newly built image under 'Compute->Compute Engine->Images' menu on your project page at https://console.developers.google.com site. You can now use the image to launch a new server instance (be sure to check "allow HTTP and HTTPS traffic"), and from the "VM Instances" menu see the running instance and its IP, as well as use ssh to connect to it.

# SSh login
Follow the instructions in the assignment

1. install gcloud
2. run `gcloud compute ssh [name of VM]`

now you can login with direct ssh

# Correct nginx settngs
On the local version the needed folders are setup with he vagrant file. These diretories are missing in the online version. This should be fixes with the fix_devops-folder.sh file in the script folder.