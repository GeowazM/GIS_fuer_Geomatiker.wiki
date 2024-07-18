#### 🗺 Was ist ein WMS-Layer? 
Ein WMS-Layer (Web Map Service Layer) ist eine Schicht in einem Geoinformationssystem (GIS), die georeferenzierte Kartenbilder über das Internet bereitstellt. Diese Bilder werden typischerweise von einem Kartenserver aus Daten erzeugt, die von einer GIS-Datenbank bereitgestellt werden¹. Ein WMS-Layer ist Teil eines Standards, der vom Open Geospatial Consortium entwickelt wurde, und ermöglicht es Benutzern, Kartenbilder abzurufen, die auf Anfrage aus verschiedenen Datenquellen zusammengestellt werden. Die Hauptfunktionen eines WMS umfassen:

- **GetCapabilities**: Liefert ein XML-Dokument mit Metainformationen über die Fähigkeiten des WMS, einschließlich der unterstützten Ausgabeformate und der verfügbaren Layer¹.
- **GetMap**: Erzeugt ein georeferenziertes Rasterbild (Karte) basierend auf den Anforderungen des Benutzers, wie gewünschte Layer, Darstellungsstile, Koordinatensystem, Kartenausschnitt und Bildgröße¹.
- **GetFeatureInfo** (optional): Bietet Informationen zu einer bestimmten Position im dargestellten Kartenausschnitt, wenn diese Funktion vom WMS unterstützt wird¹.

WMS-Layer sind nützlich für die Einbettung von Karten in Webseiten oder die Integration in GIS-Anwendungen, da sie eine flexible und interoperable Methode zur Kartenvisualisierung bieten.

</br>

#### Ein Beispiel findest du hier: [WMS LGL-BW ALKIS Basis transparent](https://www.geoportal-bw.de/geonetwork/srv/ger/catalog.search#/metadata/d770c19b-85c8-fc00-f439-e17e3d771eb4)

</br>

(1) [Web Map Service Wikipedia](https://de.wikipedia.org/wiki/Web_Map_Service)
(2) [Anleitung zur Nutzung eines Web Map Service (WMS)](https://www.bezreg-koeln.nrw.de/system/files/media/document/file/geobasis_webdienste_anleitung_wms.pdf)
(3) [Web Map Service - Wikipedia](https://en.wikipedia.org/wiki/Web_Map_Service)
(4) [Hinzufügen von WMS-Services—ArcGIS Pro | Dokumentation - Esri](https://pro.arcgis.com/de/pro-app/latest/help/data/services/add-wms-services.htm)
