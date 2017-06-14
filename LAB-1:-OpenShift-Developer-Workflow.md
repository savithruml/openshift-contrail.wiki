# RedHat OpenShift Container Platform

## INTRODUCTION

This guide will demonstrate,

* How to create a new project in OpenShift
* Launch your first application
* Learn how to trigger new builds/images when you make your first Github commit

## RESOURCES

   * [OpenShift Blog](http://www.opencontrail.org/red-hat-openshift-container-platform-with-opencontrail-networking/)
   
   * [OpenShift-Contrail Demo](https://www.youtube.com/watch?v=_vdwY1ux_gg)

## TRY IT OUT

* [Sign up](https://manage.openshift.com/) for OpenShift online

* [Sign up](https://github.com) for a GitHub account if you don't have one

* Login to OpenShift online & click **Open Web Console**
<br /><br />![Web Console](https://github.com/savithruml/openshift-contrail/blob/master/images/login-to-console.png)

* Click **New Project** 
<br /><br />![New Project](https://github.com/savithruml/openshift-contrail/blob/master/images/new-project.png)

* Provide a unique _name, display name_ & click **Create**
<br /><br />![Project Info](https://github.com/savithruml/openshift-contrail/blob/master/images/project-info.png)

* Click on **Add to Project**, select **Python** under _Browse Catalog_ & select **Django + PostgreSQL (Persistent)**
<br /><br />![Add to project](https://github.com/savithruml/openshift-contrail/blob/master/images/catalog.png)
<br /><br />![Python Django](https://github.com/savithruml/openshift-contrail/blob/master/images/python-django-1.png)

* Login to Github, & fork `https://github.com/openshift/django-ex`. You must now have your own **django-ex** repository (Like https://github.com/<your-github-username>/django-ex). Copy this **URL**
<br /><br />![Fork](https://github.com/savithruml/openshift-contrail/blob/master/images/fork-github.png)

* Now copy the URL `https://github.com/<your-github-username>/django-ex` & go back to OpenShift

* In the window `My-Project > Add to Project > Catalog > Django + PostgreSQL (Persistent)` add your github URL to the `Git Repository URL` field. Click **Create**
<br /><br />![GitHub URL](https://github.com/savithruml/openshift-contrail/blob/master/images/python-django-2.png)

* In the next window, you will be given instructions to download the OpenShift client & also to create your first project. There is also a **URL** under `Making code changes` block. Save this **URL**

* Go to `https://github.com/<your-github-username>/django-ex/settings/hooks` & paste the URL you saved from the previous step into the `Payload URL` section & click **Add Webhook**

* This should automatically start a build. Make some changes to the code, commit the changes. A new build should start automatically.
    