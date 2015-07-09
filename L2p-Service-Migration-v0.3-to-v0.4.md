## LAS2peer v0.3 to v0.4 Service Migration Guide

### Swagger 2.0
With LAS2peer v0.4 we upgraded to Swagger 2.0. In order to make development easier and less confusing we removed the old Swagger 1.2 implementation and annotations.

This means you have to remove old imports from _i5.las2peer.restMapper.annotations.*_ and replace them with imports from the _javax.ws.rs.*_ package. The names basically stay the same, but 'name' field is now called 'value'.

Furthermore you have to replace imports from _i5.las2peer.restMapper.annotations.swagger.*_ with imports from _io.swagger.annotations.*_. Here the @Summary and @Notes method annotations merged into @ApiOperation. This means **@Summary("summary text")** and **@Notes("very large notes text")** become **@ApiOperation(value = "summary text", notes = "very large notes text")**. Migration like this can be done with a regex.

search:

`@Summary\("(.*)"\)\n(\s+)@Notes\("(.*)"\)\n`

replace:

`@ApiOperation\(value = "\1",\n\2notes = "\3"\)\n`

The value _defaultValue_ is now handled as an annotation itself.
In conclusions this means you have to change annotations like **@QueryParam(name = "test", defaultValue = "0")** to **@QueryParam(value = "test") @DefaultValue(value = "0")** or even shorter **@QueryParam("test") @DefaultValue("0")**. Which can be done with some kind of regex.

search:

`@(\S*)Param\(name\s*=\s*(.*),\s*defaultValue\s*=\s*([^\)]*)\)`

replace:

`@\1Param\(\2\) @DefaultValue\(\3\)`

Furthermore please notice that all **@Path annotations MUST start with a slash (/)**. This is a Swagger 2.0 requirement. Again this can be checked and corrected by regex.

search:

`@Path\("([^/])`

replace:

`@Path\("/\1`

Each LAS2peer service has to be annotated with **@Api** and **@SwaggerDefinition** replacing old **@ApiInfo** to generate a Swagger Documentation. Please take a look at the [TemplateProject](https://github.com/rwth-acis/LAS2peer-Template-Project/blob/f576677e66df635530ce9fe4252d2f8afc432b93/src/main/i5/las2peer/services/servicePackage/TemplateService.java#L55) as example.