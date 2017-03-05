Das Composite ist eine komplette Facade zu dem [IcePDF](http://www.icesoft.org/java/projects/ICEpdf/overview.jsf) Viewer (Open Source Edition)  

Das entsprechende Composite heißt "PDFViewer". Bei der Generierung müssen die Standardwerte wie bei jedem Composite übergeben werden (Parent-Composite und Style). 

Zusätzlich muss noch ein Objekt vom Typ "PDFViewerProperties" übergeben werden. Dies Objekt dient der Konfiguration des Viewers. Für die offensichtlichsten Änderungen bringt die Klasse entsprechende Methoden mit.<br>
Weitere Optionen können dem [Developer Guide](http://www.icesoft.org/wiki/display/PDF/Customizing+the+Viewer) entzogen werden. Diese können mit der Methode "setProperty" gesetzt werden.  
  
Nachdem der Viewer erzeugt wurde kann dann das Dokument übergeben werden. Dies kann entweder im Format einer URL geschehen, aber auch als ByteArray. Bei der Verwendung der Übergabe per ByteArray muss zudem noch eine Quellenangabe wie die URL woher es kommt angegeben werden. Dies wird vom Framework benötigt.

Ein beispielhafter Code könnte dann so aussehen:<br>
`PDFViewerProperties pDFViewerProps = new PDFViewerProperties();`<br>
`pDFViewerProps.showUtilityPane(false);`<br>
`pDFViewerProps.showUtility(false);`<br>
`pDFViewerProps.showZoom(false);`<br>
`PDFViewer pdfViewer = new PDFViewer(parent, SWT.NONE, pDFViewerProps);`<br>
`pdfViewer.openDocument(url);`<br>

Um den Viewer direkt anzusteuern (z.B. um ihn in eine bestehende GUI einzubinden) kann man sich aus dem PDFViewer einen PDFController holen. Dieser PDFController steuert dann als Dritt API den SwingController sowie dessen Dokument des IcePDF Projekts an.
