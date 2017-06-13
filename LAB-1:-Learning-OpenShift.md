# RedHat Openshift Origin - Lab

* [Sign up](https://manage.openshift.com/) for OpenShift online

* [Sign up](https://github.com) for a GitHub account if you don't have one

* Login to OpenShift online & click **Open Web Console**

* Click **New Project**

* Provide a _name, display name_ & click **create**

* Click on **Add to Project**, select **Javascript** under _Browse Catalog_ & select **Node.js + MongoDB (Persistent)**

* Login to Github, & fork `https://github.com/openshift/django-ex`. You must now have your own **nodejs-ex** repository. Copy the **URL**

* Now copy the URL `https://github.com/<your-github-username>/django-ex` & go back to OpenShift

* In the window `My-Project > Add to Project > Catalog > Node.js + MongoDB (Persistent)` add your github URL to the `Git Repository URL` field. Click **Create**

* In the next window, you will be given instructions to download the OpenShift client & also to create your first project. There is also a **URL** under `Making code changes` block. Save this **URL**

* Go to `https://github.com/<your-github-username>/django-ex/settings/hooks` & paste the URL you saved from the previous step into the `Payload URL` section & click **Add Webhook**

* This should automatically start a build. Make some changes to the code, commit the changes. A new build should start automatically.
    
