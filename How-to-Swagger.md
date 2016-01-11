# Serving Swagger for a LAS2peer Service

Once you have created your restful LAS2peer service, you should provide good documentation for external developers. LAS2peer uses [Swagger](http://swagger.io/) for this purpose. With a couple of additional annotations to your service, LAS2peer (in particular the LAS2peer Web Connector) auto-generates Swagger documents and hosts them along with your service. This tutorial provides instructions on how to achieve this in two steps.

## 1. Annotate your service

Take a look at the available Swagger annotations on this [documentation](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X) to make your LAS2peer service swagger-ready by adding the required annotations to your service.

An example for an Swagger annotated service is the [TemplateService](https://github.com/rwth-acis/LAS2peer-Template-Project/blob/master/src/main/i5/LAS2peer/services/servicePackage/TemplateService.java) itself.

## 2. Get Swagger API Listing
The Swagger API listing's endpoint is Swagger compliant under http(s)://ROOT_URL/swagger.json and serves all Swagger documentations known to this WebConnector instance. For your local running instance this is usually: [http://localhost:8080/swagger.json](http://localhost:8080/swagger.json)

## 3. Integrate Swagger with OpenID Connect
The WebConnector sets up the default OIDC provider (hardcoded to `https://api.learning-layers.eu/o/oauth2`) as security definition and tells Swagger to use Authentication for each method.
To use OpenID Connect in Swagger-UI, you need to register a client at the default provider (see https://github.com/learning-layers/openid-connect-button for instructions). Then download [Swagger UI](https://github.com/swagger-api/swagger-ui), open `dist/index.html`, find these lines in the code and fill in `clientId`, `clientSecret` and `appName`:

    if(typeof initOAuth == "function") {
        initOAuth({
            clientId: "your-client-id",
            clientSecret: "your-client-secret-if-required",
            realm: "your-realms",
            appName: "your-app-name", 
            scopeSeparator: ",",
            additionalQueryStringParams: {}
        });
    }

Done!