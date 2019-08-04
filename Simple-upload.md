This page explains how to upload a file to the server using the "simple" upload processor.

## Protocol
### POST /feed

Headers:
 - `CPSU-Key`: A valid access key.
 - `CPSU-Processor`: A valid processor name. For a simple upload it's `simple`.
 - `Content-Type`: A valid [MIME Type](https://www.freeformatter.com/mime-types-list.html).

Body:
 - The raw file to upload

Response format: JSON

Valid response (200):
 - `name`: The name of the created file
 - `accessKey`: The access key for the file

Invalid response (400-499):
 - `message`: A message containing informations about the error

## Examples
### Java
```java
/**
 * Upload a file to the cpsu server
 * @param file The file to upload (e.g. new File("test.png"))
 * @param fileType A valid mime type for the file (e.g. "image/png")
 * @param url The target url (e.g. new URL("http://host:port/feed"))
 * @param key A valid access key (e.g. "6afd86ec95cd006c18cb16d6ba0d350f")
 */
public static void upload(File file, String fileType, URL url, String key) throws IOException {
    final HttpURLConnection connection = (HttpURLConnection) url.openConnection();

    connection.setRequestMethod("POST");
    connection.addRequestProperty("Content-Type", fileType);
    connection.addRequestProperty("CPSU-Key", key);
    connection.addRequestProperty("CPSU-Processor", "simple");
    connection.setDoOutput(true);

    try (OutputStream outputStream = connection.getOutputStream()) {
        outputStream.write(Files.readAllBytes(file.toPath()));
    } catch (Exception e) {
        System.out.println("Unable to send file");
        throw e;
    }

    try (final InputStreamReader reader = new InputStreamReader(connection.getInputStream())) {
        final JsonObject json = (JsonObject) new JsonParser().parse(reader);

        System.out.println("File name: " + json.get("name").getAsString());
        System.out.println("Access key: " + json.get("accessKey").getAsString());
    } catch (Exception e) {
        System.out.println("Upload failed");
        e.printStackTrace();
        System.out.println("Trying to read error message");

        try (final InputStreamReader reader = new InputStreamReader(connection.getErrorStream())) {
            final JsonObject json = (JsonObject) new JsonParser().parse(reader);

            System.out.println("Error message: " + json.get("message").getAsString());
        } catch (Exception ex) {
            System.out.println("Unable to read error message");
            throw ex;
        }
    }
}
```

### JavaScript
```javascript
const request = require('request'), fs = require('fs');

const url = "http://host:port/feed"; // The target url
const key = "6afd86ec95cd006c18cb16d6ba0d350f"; // A valid access key
const file = "test.png"; // The file to upload
const fileType = "image/png"; // A valid mime type for the file

request({
    method: 'POST',
    url: url,
    headers: {
        'CPSU-Key': key,
        'CPSU-Processor': 'simple',
        'Content-Type': fileType,
        'Content-Length': (fs.statSync(file).size)
    },
    body: fs.createReadStream(file)
}, (error, response, body) => {
    if (error) {
        console.log("Unable to upload file", error);
        return;
    }

    let json = JSON.parse(body);
    if (response.statusCode === 200) {
        console.log("Name: " + json.name);
        console.log("Access Key: " + json.accessKey);
    } else {
        console.log("Status Code: " + response.statusCode);
        console.log("Error message: " + json.message);
    }
});
```