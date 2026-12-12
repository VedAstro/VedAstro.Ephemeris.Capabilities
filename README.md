# VedAstro Ephemeris · Supported Objects & Options

Explore the objects, house systems, ayanamsas, data sources, and calculation methods exposed by VedAstro. Each example uses an official VedAstro SDK and runs on the public API free tier.

[Open the API builder](https://vedastro.org/Swiss-Ephemeris-Fixed-Star-Catalog-Supported-Objects-Free-API-Builder.html) · [Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS)

## Pick a scenario

| Scenario | What it answers | What to read |
| --- | --- | --- |
| `find-a-star` | What identifier should I send when a user searches for Sirius? | Read the matching stars to get the identifier used in future calculations. |
| `house-system-picker` | Which house systems can my app offer? | Use the houseSystems list to populate the picker. |
| `browse-stars` | How can my app load the next page of its star list? | Use the stars array for this page. Increase the offset by the page size for the next one. |

For the first scenario, the SDK calls `EphemerisCapabilities` with the following parameters. Edit [scenarios.json](scenarios.json) to try your own inputs. Times with a trailing `Z` are in UTC.

```json
{
  "starQuery": "Sirius",
  "starLimit": 3
}
```

## Run it with an SDK

Run the commands from this repository. Replace `find-a-star` with any scenario name from the table. The scripts print the relevant fields from the response.

### Python

Use Python 3.10 or later. Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py find-a-star
```

### Node.js

Use Node.js 22 or later.

```sh
npm ci
node run.cjs find-a-star
```

### Java

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java find-a-star
```

### Go

Use Go 1.26 or later.

```sh
go mod download
go run . find-a-star
```

### Dart

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart find-a-star
```

### PHP

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php find-a-star
```

When running many scenarios on the free tier, pause if the API reports HTTP 429.
