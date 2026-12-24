# 🔭 Fixed Star Catalog & API Options · VedAstro Ephemeris

Search fixed stars and find supported objects, house systems, and ayanamsas before building your app.

[**Try the live API builder ↗**](https://vedastro.org/Swiss-Ephemeris-Fixed-Star-Catalog-Supported-Objects-Free-API-Builder.html) · [Explore the sky ↗](https://vedastro.org/Swiss-Ephemeris-Sky-Explorer.html) · [Run an SDK example](#-run-an-example)

[![The catalog identifiers for Sirius and Regulus next to the number of house systems](./docs/example.png)](https://vedastro.org/Swiss-Ephemeris-Fixed-Star-Catalog-Supported-Objects-Free-API-Builder.html)

## Worked example

**What identifier should I send when a user searches for Sirius?**

Open the live builder, paste this into **Request JSON**, and run the request. You can try it without an API key.

```json
{
  "starQuery": "Sirius",
  "starLimit": 3
}
```

Sirius is listed as **alCMa**. Use **`star:Sirius`** as the object identifier in a positions request.

<details>
<summary>See the API response excerpt</summary>

Values are rounded for readability.

```json
{
  "stars": [
    {
      "name": "Sirius",
      "designation": "alCMa",
      "object": "star:Sirius"
    }
  ]
}
```

</details>

## Which star can my application request?

A star may have a familiar proper name and a catalog designation. A search interface needs a way to map what a reader types to an identifier the calculation service accepts. This endpoint exposes the installed catalog and engine options for that lookup. [Swiss Ephemeris fixed-star names and lookup rules](https://www.astro.com/swisseph/swephprg.htm#fixed-stars-functions).

### Building a star picker

Search for a familiar star such as Sirius. Display the returned name and keep its object identifier as the value sent to the positions builder. Page longer result sets with the offset and limit. Recording the engine version alongside a saved lookup gives you a reference when comparing installations.

## 🚀 Run an example

Clone this repo, then run either set of commands from its root. The examples use the official SDKs and work on the public free tier. Pick any scenario name from the list below.

**Python 3.10+** · Activate a virtual environment before installing.

```sh
python -m pip install -r requirements.txt
python run.py find-a-star
```

**Node.js 22+**

```sh
npm ci
node run.cjs find-a-star
```

The same scenarios also run in [Java, Go, Dart, and PHP](#-more-sdks).

## 🎯 Pick a scenario

1. **What identifier should I send when a user searches for Sirius?**
   Run `find-a-star`. Read the matching stars to get the identifier used in future calculations.

2. **Which house systems can my app offer?**
   Run `house-system-picker`. Use the houseSystems list to populate the picker.

3. **How can my app load the next page of its star list?**
   Run `browse-stars`. Use the stars array for this page. Increase the offset by the page size for the next one.

4. **Which catalog ID should I use for Regulus?**
   Run `find-regulus`. Read the object field for a matching entry.

5. **Which offsets can I offer in my chart settings?**
   Run `zodiac-settings`. Use the ayanamsas list as the source for your settings menu.

Edit the inputs and output fields in [scenarios.json](./scenarios.json) to make a scenario your own. A trailing `Z` in a timestamp means UTC.

## 🧰 More SDKs

<details>
<summary>Java</summary>

Use JDK 21 and Git. Set `JAVA_HOME` to your JDK. On Windows, enter `.sdk-java`, run `.\mvnw.cmd -DskipTests package`, then return to the example directory for the `java` command.

```sh
git clone https://github.com/VedAstro/VedAstro.Java.git .sdk-java
git -C .sdk-java checkout --detach ecc37ecdf4f4ecfe9f05a39e83f929fea062ca5d
(cd .sdk-java && ./mvnw -DskipTests package)
java --class-path .sdk-java/target/vedastro-1.0.0.jar Run.java find-a-star
```

</details>

<details>
<summary>Go</summary>

Use Go 1.26 or later.

```sh
go mod download
go run . find-a-star
```

</details>

<details>
<summary>Dart</summary>

Use Dart 3 and Git.

```sh
dart pub get
dart run run.dart find-a-star
```

</details>

<details>
<summary>PHP</summary>

Use PHP 8.1 or later with the OpenSSL extension enabled and Git.

```sh
git clone https://github.com/VedAstro/VedAstro.PHP.git .sdk-php
git -C .sdk-php checkout --detach 03a0ae047fdf0038aae6c9b1385970cabccc7ee1
php run.php find-a-star
```

</details>

If you hit the free-tier limit while trying several examples, wait a minute and run the next one.

[Browse all Ephemeris repos from the Python index](https://github.com/VedAstro/VedAstro.Ephemeris.Python) · [Node.js index](https://github.com/VedAstro/VedAstro.Ephemeris.NodeJS) · [MIT license](./LICENSE)

Free API requests are rate limited. For projects that need unlimited calls, VedAstro offers an optional **$1/month plan**. [Developer API pricing](https://vedastro.org/Developer-API-Pricing.html)
