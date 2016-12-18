# 1st Project: Welcome products

## Step by step instructions with example

### Creating Resources:

**Package:**

	org.dinesh.softarica.productService.resources

_**Java File in above Package:**_

**ProductResource.java**

package org.dinesh.softarica.productService.resources;

import javax.ws.rs.GET; <br>
import javax.ws.rs.Path; <br>
import javax.ws.rs.Produces; <br>
import javax.ws.rs.core.MediaType; <br>

@Path("/products") <br>
public class ProductResource {
	
	@GET
	@Produces(MediaType.TEXT_PLAIN)
	public String getProducts() {
		return "Welcome Products";
	}

}

Note: There are three annotations used in project named “Welcome Products: <br>
@Path(“/products") <br>
@GET <br>
@Produces(MediaType.TEXT_PLAIN) <br>

**How it works:**

Before you analyze, look at web.xml file.

<web-app..>

    <servlet>
        <servlet-name>Jersey Web Application</servlet-name>
        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
        <init-param>
            <param-name>jersey.config.server.provider.packages</param-name>
            <param-value>org.dinesh.softarica.productService</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>Jersey Web Application</servlet-name>
        <url-pattern>/webapi/*</url-pattern>
    </servlet-mapping>
</web-app>


1. First of all <init-param> tag is used inside <servlet>. In <init-param> we have two tags: <param-name> and <param-value>

2. The package inside <param-name> is scanned and find the class called productService which contains one method - getProducts.

3. Finally getProducts method return the String “Welcome Products”.

To see the output, the url will be:

http://localhost:8080/productService/webapi/products