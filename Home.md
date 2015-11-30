Welcome to the geojson wiki!

# How to use

## In a Java Application

You can use Jackson JSON reading from any Java code in any context (server or client). Just grab an ObjectMapper and read or write JSON. The following example reads GeoJSON from from a file:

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
