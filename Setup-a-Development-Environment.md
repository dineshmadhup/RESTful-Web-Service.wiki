### Maven Project Setup for REST

## Step by Step instructions:

**Step:1**
<p>Open your pre-installed Eclipse IDE then go to top window and select FILE => NEW => PROJECT.</p>
![](http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-1.png)

**Step:2**
<p>In select wizard window find Maven then select "Maven Project" followed by Next button.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-2-300x287.png" alt="rest-product-2" width="300" height="287" class="aligncenter size-medium wp-image-357" />

<h4>Step:3</h4>
<p>In this step, make sure you choose the project location where you would like to save your project for future use. I am choosing default location.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-3-300x265.png" alt="rest-product-3" width="300" height="265" class="aligncenter size-medium wp-image-361" />

<h4>Step:4</h4>
<p>We are building web service using JAX-RS and Jersey. So in filter section, type jersey, you should able to see "jersey-quickstart-webapp" as an Artifact Id as shown below:</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-4-1024x889.png" alt="rest-product-4" width="1024" height="889" class="aligncenter size-large wp-image-362" />
<br>
<p>If you don't see as advised in step-4, then you need to add one. Go ahead and press "Add Archtype" button and fill the form as shown in below diagram and press OK.</p><span>You can find and choose latest version of archetype. At this moment 2.16 is latest one.</span>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-5-1024x899.png" alt="rest-product-5" width="1024" height="899" class="aligncenter size-large wp-image-365" />

<h4>Step:5</h4>
<p>In this step give the name of Group Id, Artifact Id and Package of your choice and click "Finish" button. Thats it. Your new web service ready now to use and customize. Yayyyyyy...</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-6-300x257.png" alt="rest-product-6" width="300" height="257" class="aligncenter size-medium wp-image-367" />

<h2>Running REST Web Service with Java using JAX-RS and Jersey</h2>
<p>Right click on your newly created project and select Run As => Run on Server.</p><span>Make sure you have previously configured any application server. I am using Tomcat for this project.</span>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-7-300x236.png" alt="rest-product-7" width="300" height="236" class="aligncenter size-medium wp-image-368" />

<h2>Select your existing Server</h4>
<p>Select any existing Server.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-8-837x1024.png" alt="rest-product-8" width="837" height="1024" class="aligncenter size-large wp-image-369" />
<br>

<h3>Result: </h3>
<p>You will see the output like this.</p>
<img src="http://www.softarica.com/wp-content/uploads/2016/12/REST-PRODUCT-9.png" alt="rest-product-9" width="968" height="400" class="aligncenter size-full wp-image-370" />
