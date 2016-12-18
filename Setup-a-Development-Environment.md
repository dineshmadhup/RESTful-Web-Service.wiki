### Maven Project Setup for REST

## Step by Step instructions:

**Step:1**
<p>Open your pre-installed Eclipse IDE then go to top window and select FILE => NEW => PROJECT.</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-1.png)

**Step:2**
<p>In select wizard window find Maven then select "Maven Project" followed by Next button.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-2-300x287.png" alt="rest-product-2" width="300" height="287" class="aligncenter size-medium wp-image-357" />

**Step:3**
<p>In this step, make sure you choose the project location where you would like to save your project for future use. I am choosing default location.</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-3.png)

**Step:4**
<p>We are building web service using JAX-RS and Jersey. So in filter section, type jersey, you should able to see "jersey-quickstart-webapp" as an Artifact Id as shown below:</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-4.png)

<br>

<p>If you don't see as advised in step-4, then you need to add one. Go ahead and press "Add Archtype" button and fill the form as shown in below diagram and press OK.</p><span>You can find and choose latest version of archetype. At this moment 2.16 is latest one.</span>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-5.png)

**Step:5**
<p>In this step give the name of Group Id, Artifact Id and Package of your choice and click "Finish" button. Thats it. Your new web service ready now to use and customize. Yayyyyyy...</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-6.png)

## Running REST Web Service with Java using JAX-RS and Jersey
<p>Right click on your newly created project and select Run As => Run on Server.</p><span>Make sure you have previously configured any application server. I am using Tomcat for this project.</span>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-7.png)

<h2>Select your existing Server</h4>
<p>Select any existing Server.</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-8.png)
<br>

<h3>Result: </h3>
<p>You will see the output like this.</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-9.png)