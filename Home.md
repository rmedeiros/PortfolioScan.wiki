Welcome to the PortfolioScan wiki!


# Implementing a New Extractor in PortfolioScan

To implement a new extractor in the `PortfolioScan` project, follow these steps:

## 1. Create a New Extractor Class

First, create a new class that implements the `MainExtractor` interface.

### ProjectExtractor

```java
package eus.onekin.portfolioscan.etl.extract;

import eus.onekin.portfolioscan.etl.extract.exception.ExtractorNotSetUpError;
import eus.onekin.portfolioscan.etl.extract.event.ProjectExtractedEvent;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;

import java.io.IOException;
import java.text.ParseException;

public class ProjectExtractor implements MainExtractor {

    private TransformerSetup transformerSetup;

    @Override
    public void setup(TransformerSetup transformerSetup) {
        this.transformerSetup = transformerSetup;
    }

    @Override
    public void extract() throws ExtractorNotSetUpError, IOException, ParseException {
        // Implement the project extraction logic here
        Project project = new Project(); // Assuming you have a Project model class
        Version version = new Version(); // Assuming you have a Version model class
        
        // Example values for model counts
        int featureModelsCount = 5;
        int variantModelsCount = 3;
        int familyModelsCount = 2;

        // Example: Trigger ProjectExtractedEvent after extraction
        ProjectExtractedEvent event = new ProjectExtractedEvent(project, featureModelsCount, variantModelsCount, familyModelsCount, version);
        triggerEvent(event);
    }

    private void triggerEvent(ProjectExtractedEvent event) {
        for (ProjectExtractionEventListener listener : listeners) {
            listener.onProjectExtracted(event);
        }
    }

    public void setListeners(List<ProjectExtractionEventListener> listeners) {
        this.listeners = listeners;
    }
}
```

### FeatureModelExtractor

```java
package eus.onekin.portfolioscan.etl.extract;

import eus.onekin.portfolioscan.etl.extract.exception.ExtractorNotSetUpError;
import eus.onekin.portfolioscan.etl.extract.event.FeatureModelExtractedEvent;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;

import java.io.IOException;
import java.text.ParseException;
import java.util.ArrayList;
import java.util.List;

public class FeatureModelExtractor implements MainExtractor {

    private TransformerSetup transformerSetup;

    @Override
    public void setup(TransformerSetup transformerSetup) {
        this.transformerSetup = transformerSetup;
    }

    @Override
    public void extract() throws ExtractorNotSetUpError, IOException, ParseException {
        // Implement the feature model extraction logic here
        Project project = new Project(); // Assuming you have a Project model class
        Version version = new Version(); // Assuming you have a Version model class

        // Example values for feature model properties
        String name = "ExampleFeatureModel";
        String id = "featureModel1";
        List<String> featureIds = new ArrayList<>(); // Populate with actual feature IDs
        int elementCount = 10;
        int featureCount = 8;
        float flexibilityRatio = 1.2f;
        int attributeCount = 5;
        int constraintCount = 2;

        // Example: Trigger FeatureModelExtractedEvent after extraction
        FeatureModelExtractedEvent event = new FeatureModelExtractedEvent(project, version, name, id, featureIds, elementCount, featureCount, flexibilityRatio, attributeCount, constraintCount);
        triggerEvent(event);
    }

    private void triggerEvent(FeatureModelExtractedEvent event) {
        for (FeatureModelExtractionEventListener listener : listeners) {
            listener.onFeatureModelExtracted(event);
        }
    }

    public void setListeners(List<FeatureModelExtractionEventListener> listeners) {
        this.listeners = listeners;
    }
}
```

## 2. Define Event and Listener Classes

Define custom event classes by extending `GeneralExtractionEvent` or any specific event class. Implement listener interfaces to handle specific events during extraction.

### ProjectExtractedEvent

```java
package eus.onekin.portfolioscan.etl.extract.event;

import eus.onekin.portfolioscan.etl.model.Project;
import eus.onekin.portfolioscan.etl.model.Version;

public class ProjectExtractedEvent extends GeneralExtractionEvent {

    private int familyModelsCount;
    private int variantModelsCount;
    private int featureModelsCount;

    public ProjectExtractedEvent(Project project, int featureModelsCount, int variantModelsCount, int familyModelsCount, Version version) {
        super(project, version);
        this.variantModelsCount = variantModelsCount;
        this.familyModelsCount = familyModelsCount;
        this.featureModelsCount = featureModelsCount;
    }

    public int getFamilyModelsCount() {
        return familyModelsCount;
    }

    public void setFamilyModelsCount(int familyModelsCount) {
        this.familyModelsCount = familyModelsCount;
    }

    public int getVariantModelsCount() {
        return variantModelsCount;
    }

    public void setVariantModelsCount(int variantModelsCount) {
        this.variantModelsCount = variantModelsCount;
    }

    public int getFeatureModelsCount() {
        return featureModelsCount;
    }

    public void setFeatureModelsCount(int featureModelsCount) {
        this.featureModelsCount = featureModelsCount;
    }
}
```

### FeatureModelExtractedEvent


```java
package eus.onekin.portfolioscan.etl.extract.event;

import eus.onekin.portfolioscan.etl.model.Project;
import eus.onekin.portfolioscan.etl.model.Version;

import java.util.List;

public class FeatureModelExtractedEvent extends GeneralExtractionEvent {

    private String name;
    private String id;
    private List<String> featureIds;

    private long elementCount;
    private long featureCount;
    private float flexibilityRatio;
    private long attributeCount;
    private long constraintCount;

    public FeatureModelExtractedEvent(Project project, Version version, String name, String id, List<String> featureIds, int elementCount, int featureCount, float flexibilityRatio, int attributeCount, int constraintCount) {
        super(project, version);
        this.name = name;
        this.id = id;
        this.featureIds = featureIds;
        this.elementCount = elementCount;
        this.featureCount = featureCount;
        this.flexibilityRatio = flexibilityRatio;
        this.attributeCount = attributeCount;
        this.constraintCount = constraintCount;
    }

    public FeatureModelExtractedEvent(Project project, Version version) {
        super(project, version);
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public List<String> getFeatureIds() {
        return featureIds;
    }

    public void setFeatureIds(List<String> featureIds) {
        this.featureIds = featureIds;
    }

    public long getElementCount() {
        return elementCount;
    }

    public void setElementCount(long elementCount) {
        this.elementCount = elementCount;
    }

    public long getFeatureCount() {
        return featureCount;
    }

    public void setFeatureCount(long featureCount) {
        this.featureCount = featureCount;
    }

    public float getFlexibilityRatio() {
        return flexibilityRatio;
    }

    public void setFlexibilityRatio(float flexibilityRatio) {
        this.flexibilityRatio = flexibilityRatio;
    }

    public long getAttributeCount() {
        return attributeCount;
    }

    public void setAttributeCount(long attributeCount) {
        this.attributeCount = attributeCount;
    }

    public long getConstraintCount() {
        return constraintCount;
    }

    public void setConstraintCount(long constraintCount) {
        this.constraintCount = constraintCount;
    }
}
```

## 3. Register Listeners

Register your custom listeners to handle events.

### ProjectExtractionEventListener

```java
package eus.onekin.portfolioscan.etl.extract.listener;

import eus.onekin.portfolioscan.etl.extract.event.ProjectExtractedEvent;

public interface ProjectExtractionEventListener {
    void onProjectExtracted(ProjectExtractedEvent event);
}
```
###FeatureModelExtractionEventListener
```java
package eus.onekin.portfolioscan.etl.extract.listener;

import eus.onekin.portfolioscan.etl.extract.event.FeatureModelExtractedEvent;

public interface FeatureModelExtractionEventListener {
    void onFeatureModelExtracted(FeatureModelExtractedEvent event);
}
```
## 4. Integrate with Main Application
Update App.java to use your custom extractors and register the necessary listeners.

```java
package eus.onekin.portfolioscan.etl;

import eus.onekin.portfolioscan.etl.extract.ProjectExtractor;
import eus.onekin.portfolioscan.etl.extract.FeatureModelExtractor;
import eus.onekin.portfolioscan.etl.extract.MainExtractor;
import eus.onekin.portfolioscan.etl.extract.listener.ProjectExtractionEventListener;
import eus.onekin.portfolioscan.etl.extract.listener.FeatureModelExtractionEventListener;
import eus.onekin.portfolioscan.etl.load.MainLoader;
import eus.onekin.portfolioscan.etl.load.loader.InfluxDBLoader;
import eus.onekin.portfolioscan.etl.transform.MainTransformer;
import eus.onekin.portfolioscan.etl.load.config.LoaderSetup;
import eus.onekin.portfolioscan.etl.transform.config.TransformerSetup;
import eus.onekin.portfolioscan.etl.extract.exception.ExtractorNotSetUpError;
import eus.onekin.portfolioscan.etl.load.loader.exception.InfluxConnectionError;

import java.io.IOException;
import java.text.ParseException;
import java.util.ArrayList;
import java.util.List;

public class App {
    public static void main(String[] args) throws ExtractorNotSetUpError, IOException, ParseException, InfluxConnectionError {
        // Create and configure ProjectExtractor
        ProjectExtractor projectExtractor = new ProjectExtractor();
        List<ProjectExtractionEventListener> projectListeners = new ArrayList<>();
        // Add project-specific listeners
        projectExtractor.setListeners(projectListeners);

        // Create and configure FeatureModelExtractor
        FeatureModelExtractor featureModelExtractor = new FeatureModelExtractor();
        List<FeatureModelExtractionEventListener> featureModelListeners = new ArrayList<>();
        // Add feature model-specific listeners
        featureModelExtractor.setListeners(featureModelListeners);

        // Set up transformers and loaders
        MainTransformer transformer = new MainTransformer();
        MainLoader mainLoader = new InfluxDBLoader();
        LoaderSetup loaderSetup = mainLoader.setup();
        TransformerSetup transformerSetup = transformer.setup(loaderSetup);
        
        projectExtractor.setup(transformerSetup);
        featureModelExtractor.setup(transformerSetup);

        // Execute extraction
        projectExtractor.extract();
        featureModelExtractor.extract();
        
        mainLoader.closeConnection();
    }
}
```