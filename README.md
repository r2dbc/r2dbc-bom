# Reactive Relational Database Connectivity Bill of Materials

This project contains the Bill of Materials for [R2DBC][r].

[r]: https://r2dbc.io

# ⚠️ This project is archived

The R2DBC BOM helped provide a consistent set of dependencies while the R2DBC specification was taking shape. 
Today, each driver manages its own release cycle, and maintaining an aggregator BOM would add synchronization overhead across implementations without a clear benefit.

## Maven

Usage in Maven

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.r2dbc</groupId>
      <artifactId>r2dbc-bom</artifactId>
      <version>(trainname)-[RELEASE|SRnnn]</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>io.r2dbc</groupId>
    <artifactId>r2dbc-spi</artifactId>
  </dependency>
</dependencies>
```

## Gradle

Usage in Gradle

```groovy
dependencies {
  implementation platform("io.r2dbc:r2dbc-bom:(trainname)-[RELEASE|SRnnn]")

  implementation("io.r2dbc:r2dbc-spi") 
}
```

## License
This project is released under version 2.0 of the [Apache License][l].

[l]: https://www.apache.org/licenses/LICENSE-2.0
