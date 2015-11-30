# How to use

1. [In a Java Application](#in-a-java-application)
1. [With Jongo/Mongo](#with-jongo)
1. [In a REST Web service](#in-a-rest-web-service)

## In a Java Application

You can use Jackson JSON reading from any Java code in any context (server or client). Just grab an ObjectMapper and read or write JSON. The following example reads GeoJSON from from a file:
```java
    URL url = this.getClass().getResource("example.json");

    try {

      ObjectMapper mapper = new ObjectMapper();
      GeoJSON geojson = mapper.readValue(url, GeoJSON.class);

      // to check that the lat/lon values are valid
      boolean isValid = geojson.isValid(new LonLatValidator()));

    } catch (JsonParseException e) {
      e.printStackTrace();
    } catch (JsonMappingException e) {
      e.printStackTrace();
    } catch (IOException e) {
      e.printStackTrace();
    }
```

# With Jongo

You can use these POJO's with Jongo to insert and retrieve GeoJSON values from MongoDB. Simply add GeoJSON values to your POJO's, for example:

```java
public class Friend {
    @MongoId // auto
    @MongoObjectId
    private String key;
    
    public String name;
    public GeoJSON location;
}
```

Populate values in the POJO and save to a collection (in this case POJO friend is added to collection friends):

```java
PointGeoJSON pt = new PointGeoJSON();
pt.coordinates = Arrays.asList(3.4,54.0);
friend.location = pt;
friends.save(friend);
```

Use normal Jongo queries to return your result with the GeoJSON populated:

```java
MongoCursor<Friend> all = friends.find("{name: 'Joe'}").as(Friend.class);
while (all.hasNext()) {
  Friend f = all.next();
  System.err.println(f.location==null?"":((PointGeoJSON)f.location).coordinates);
}
```

To get the above examples to work you'll also need the Jongo dependencies:

```xml
		<dependency>
			<groupId>org.jongo</groupId>
			<artifactId>jongo</artifactId>
			<version>1.2</version>
		</dependency>
		<dependency>
			<groupId>org.mongodb</groupId>
			<artifactId>mongodb-driver</artifactId>
			<version>3.2.0-rc0</version>
		</dependency>
		<dependency>
			<groupId>de.undercouch</groupId>
			<artifactId>bson4jackson</artifactId>
			<version>2.5.0</version>
		</dependency>
```

# In a REST Web service

The following is an example of a JAX-RS RESTful service that can consume and produce GeoJSON.

```java

@Path("/json/location")
public class GeoJSONService {

  @GET
  @Path("/get")
  @Produces(MediaType.APPLICATION_JSON)
  public GeoJSON getLocation() {
    GeoJSON result = ...; // load GeoJSON from database
    return result;
  }

  @POST
  @Path("/post")
  @Consumes(MediaType.APPLICATION_JSON)
  public Response createLocation(GeoJSON geoJson) {
    // save GeoJson to database ...
  }
}
```