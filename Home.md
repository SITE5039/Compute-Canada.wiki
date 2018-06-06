# Table of Contents  
[What is Compute Canada?](#header1)  
[Why do you care?](#header2)  
[Creating your Compute Canada account](#header3) 
  
<a name="header1"/>

## What is Compute Canada?
Compute Canada is an infrastructure of "supercomputers":: four clusters with lots of CPUs/GPUs designed for high performance computing each hosted by a different Canadian university.

The names of the clusters are:
* Arbutus: hosted by U of Victoria
* Cedar: hosted by SFU
* Graham: hosted by Waterloo
* Niagara: hosted by U of T

![](https://github.com/SITE5039/Compute-Canada/blob/master/Capture2.PNG)

Even though they are physically in different parts of the country, all of the clusters are accessible to students/faculty in any Canadian university. So the map above is just to satiate your curiosity -- we can treat all the clusters like they are down the street.

The two clusters called Cedar and Graham are of particular interest because they host a large number of GPUs.

Below are the specs for the Cedar and Graham clusters

![](https://github.com/SITE5039/Compute-Canada/blob/master/Capture1.PNG)

Here and here you can find general information about the Compute Canada clusters/infrastructure.

The Compute Canada wiki is an excellent/comprehensive source of information about Compute Canada. It includes video tutorials and much, much more -- I highly encourage you to have a look.

<a name="header2"/>

## Why do you care?
My understanding is that most (all?) of you are doing thesis work related to machine learning. Most machine learning algorithms require a heavy amount of RAM and CPU resources, and are highly parallelizable.

This means that machine learning algorithms are prime targets for acceleration via high performance computing resources -- whether via high RAM, many-core, or GPUs.

That's just a fancy phrasing to say that your code will run better on a better machine -- duh.

Sometimes that can mean the difference between waiting 10 days for your job to finish versus waiting 1 hour. In other words, Compute Canada can save you time.

As a side benefit, the tools you will learn may be useful on the job market -- assuming you want to work in industry and/or continue doing machine learning work.

<a name="header3"/>

## Creating your Compute Canada account
To get access to the Compute Canada clusters you need to get a Compute Canada account.

This is easy but the process of confirmation takes a few days.

Fill out the application form here: https://ccdb.computecanada.ca/account_application

Most fields are obvious, but a few are not:

* On the first page, "Consent to Access User Data"
  * They explain that it's only for support purposes and occasionally needed to help you. I recommend saying yes, because otherwise they may not be able to get into you account to fix things if you need help. Of course this is your choice.
* On the next page, under "Institution", pick "CAC: University of Ottawa"
* For Department, I chose "School of Electrical Engineering and Computer Science"
* For sponsor, type in <will add when repo becomes private>
  * This is prof Mao's "Compute Canada Role ID"

You will then get a confirmation e-mail, followed by a verification of your account by Compute Canada, and finally prof Mao will get a confirmation e-mail. The whole confirmation takes a few days.
