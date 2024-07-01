Welcome to the PortfolioScan wiki!


# Implementing a New Extractor

To implement a new extractor in the `PortfolioScan` project, follow these steps:

## 1. Create a New Extractor Class

First, create a new class that implements the `MainExtractor` interface.

```java
package eus.onekin.portfolioscan.etl.extract;

import eus.onekin.portfolioscan.etl.extract.exception.ExtractorNotSetUpError;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;

import java.io.IOException;
import java.text.ParseException;

public class CustomExtractor implements MainExtractor {

    @Override
    public void setup(TransformerSetup transformerSetup) {
        // Set up your extractor with the provided transformer setup
    }

    @Override
    public void extract() throws ExtractorNotSetUpError, IOException, ParseException {
        // Implement the extraction logic here
    }

    @Override
    public void setup() {
        // Implement setup logic if needed
    }
}
```

## 2. Define Event and Listener Classes

Define custom event classes if necessary by extending `GeneralExtractionEvent` or any specific event class. Implement listener interfaces to handle specific events during extraction.

```java
package eus.onekin.portfolioscan.etl.extract.event;

import eus.onekin.portfolioscan.etl.model.Project;
import eus.onekin.portfolioscan.etl.model.Version;

public class CustomExtractionEvent extends GeneralExtractionEvent {

    public CustomExtractionEvent(Project project, Version version) {
        super(project, version);
    }

    // Add additional fields and methods as needed
}
```

```java
package eus.onekin.portfolioscan.etl.extract.listener;

import eus.onekin.portfolioscan.etl.extract.event.CustomExtractionEvent;

public interface CustomExtractionEventListener {
    void onCustomExtraction(CustomExtractionEvent event);
}
```

## 3. Register Listeners

Register your custom listeners to handle events.

```java
package eus.onekin.portfolioscan.etl.extract;

import eus.onekin.portfolioscan.etl.extract.event.CustomExtractionEvent;
import eus.onekin.portfolioscan.etl.extract.listener.CustomExtractionEventListener;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;

import java.io.IOException;
import java.text.ParseException;
import java.util.List;

public class CustomExtractor implements MainExtractor {

    private List<CustomExtractionEventListener> customListeners;

    @Override
    public void setup(TransformerSetup transformerSetup) {
        // Set up your extractor with the provided transformer setup
    }

    @Override
    public void extract() throws ExtractorNotSetUpError, IOException, ParseException {
        // Implement the extraction logic here

        // Trigger custom event
        for (CustomExtractionEventListener listener : customListeners) {
            listener.onCustomExtraction(new CustomExtractionEvent(...));
        }
    }

    @Override
    public void setup() {
        // Implement setup logic if needed
    }

    public void setCustomListeners(List<CustomExtractionEventListener> listeners) {
        this.customListeners = listeners;
    }
}
```

## 4. Integrate with Main Application

Update `App.java` to use your custom extractor.

```java
package eus.onekin.portfolioscan.etl;

import eus.onekin.portfolioscan.etl.extract.CustomExtractor;
import eus.onekin.portfolioscan.etl.extract.MainExtractor;
import eus.onekin.portfolioscan.etl.load.MainLoader;
import eus.onekin.portfolioscan.etl.load.loader.InfluxDBLoader;
import eus.onekin.portfolioscan.etl.transform.MainTransformer;
import eus.onekin.portfolioscan.etl.load.config.LoaderSetup;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;
import eus.onekin.portfolioscan.etl.extract.exception.ExtractorNotSetUpError;
import eus.onekin.portfolioscan.etl.load.loader.exception.InfluxConnectionError;

import java.io.IOException;
import java.text.ParseException;

public class App {
    public static void main(String[] args) throws ExtractorNotSetUpError, IOException, ParseException, InfluxConnectionError {
        MainExtractor extractor = new CustomExtractor();
        MainTransformer transformer = new MainTransformer();
        MainLoader mainLoader = new InfluxDBLoader();
        LoaderSetup loaderSetup = mainLoader.setup();
        TransformerSetup transformerSetup = transformer.setup(loaderSetup);
        extractor.setup(transformerSetup);

        extractor.extract();
        mainLoader.closeConnection();
    }
}
```

By following these steps, you can implement and integrate a new extractor in the `PortfolioScan` project, ensuring that it adheres to the ETL-based architecture.

