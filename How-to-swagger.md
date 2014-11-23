# Serving Swagger for a las2peer Service

Once you have created your RESTful las2peer service, you should provide good documentation for external developers. las2peer uses [Swagger](https://helloreverb.com/developers/swagger) for this purpose. With a couple of additional annotations to your service, las2peer (in particular the las2peer REST Mapper) can auto-generate Swagger documents, such that you can host them along with your service. This tutorial provides instructions on how to achieve this in two steps.

## 1. Annotate your service

Follow the instructions in this [tutorial](https://github.com/rwth-acis/LAS2peer-RESTMapper/wiki/Swagger#swagger-annotations) to make your las2peer service Swagger-ready by adding the required annotations to your service.

## 2. Create Swagger endpoints

Now add two methods for serving Swagger resource listing and API declarations for your service.

```
@GET
@Path("api-docs")
@Produces(MediaType.APPLICATION_JSON)
public HttpResponse getSwaggerResourceListing(){
  return RESTMapper.getSwaggerResourceListing(this.getClass());
}
	
@GET
@Path("api-docs/{tlr}")
@Produces(MediaType.APPLICATION_JSON)
public HttpResponse getSwaggerApiDeclaration(@PathParam("tlr") String tlr){
  return RESTMapper.getSwaggerApiDeclaration(this.getClass(),tlr, epUrl);
}
```