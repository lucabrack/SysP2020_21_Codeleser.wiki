# Info String vom Raspberry Pi

Die Informationen des Bildes werden in einem einzigen, langen String versendet. Die einzelnen Infos sind mit Kommas getrennt und kommen in folgender Reihenfolge daher:

* Position Suchbereich
* Grösse Suchbereich
* Fokus Suchbereich
* Anzahl gefundener Formen im Suchbereich
* Kontur Features
* Approximations Features
* Konvexe Hüllen Features
* Kleinstes Rechteck Features
* Kleinstes Rechteck rotiert Features
* Kleinster Kreis Features

## Bespielprogramm zur Organisation der Daten

Der Info String sieht in plain-text so aus:

```
0.483474,0.483143,0.251895,3,8,contour,0.249382,0.722621,0.008874,0.111802,147,0.789100,0.635032,0.000691,0.041333,64,0.759859,0.576405,0.001201,0.054346,84,0.809501,0.681873,0.051798,0.379410,547,0.250158,0.721962,0.063152,0.427906,597,0.700451,0.229352,0.004932,0.078820,131,0.699660,0.228580,0.031065,0.167457,219,0.134523,0.229464,0.022845,0.178968,223,approximation,0.250721,0.721016,0.007499,0.086527,4,0.786736,0.634703,0.000490,0.027525,3,0.761753,0.578976,0.000962,0.037579,5,0.805375,0.661086,0.046321,0.306975,3,0.249970,0.722127,0.061018,0.391585,8,0.701914,0.225240,0.003723,0.061239,4,0.692587,0.228003,0.023043,0.147593,5,0.131773,0.230847,0.021366,0.166294,3,hull,0.249444,0.722153,0.009757,0.091298,17,0.789630,0.636200,0.000982,0.030236,15,0.759094,0.575849,0.001614,0.038440,15,0.812391,0.690472,0.066124,0.311703,20,0.249407,0.722697,0.125332,0.350783,15,0.700693,0.228112,0.005266,0.065790,28,0.699781,0.228557,0.031483,0.157952,41,0.134785,0.229370,0.024294,0.169246,16,rectangle,0.250975,0.722222,0.015142,0.122721,4,0.789987,0.636225,0.001710,0.041374,4,0.758127,0.576865,0.002692,0.051893,4,0.815995,0.716134,0.182045,0.426367,4,0.249025,0.722983,0.247074,0.495792,4,0.701560,0.226788,0.007426,0.086255,4,0.702211,0.229072,0.041149,0.202665,4,0.133940,0.197869,0.045658,0.213184,4,box,0.248375,0.722983,0.010700,0.103140,4,0.790600,0.635706,0.001259,0.036256,4,0.759863,0.573065,0.002162,0.047557,4,0.827048,0.748097,0.097975,0.353943,4,0.247935,0.723233,0.132881,0.363480,4,0.699857,0.229141,0.006550,0.080944,4,0.698561,0.227470,0.040192,0.200234,4,0.158609,0.241518,0.044138,0.210018,4,circle,0.249043,0.719178,0.012005,0.097116,50,0.791202,0.633943,0.001577,0.035957,50,0.756324,0.579148,0.002715,0.046796,50,0.814645,0.755708,0.228651,0.422819,50,0.247856,0.723744,0.205287,0.400634,50,0.700146,0.224506,0.006744,0.072930,50,0.698968,0.229072,0.036846,0.169933,50,0.133453,0.224505,0.051382,0.200479,50 
```

Diesen spezifischen Info-String erhielt ich für folgendes Bild:

![05_roi_approximation](https://user-images.githubusercontent.com/72540369/104593275-bef4b980-566f-11eb-9b28-8d69253ffca1.png)

Mit dem nachfolgenden Java-Beispielcode kann der String in einem zweidimensionalem Array angeordnet werden:

```Java
/*
 * Convert Info String from Raspi to a 2D Array
 */
public Float[][] string2Array(String infoFromRaspi) {
	
	// Split long Info String into List
	String[] strArr = infoFromRaspi.split(",");
	
	// Extract Information about Region of Interest
	// This can be used to validate the Image
	float roi_x = Float.parseFloat(strArr[0]);
	float roi_y = Float.parseFloat(strArr[1]);
	float roi_Area = Float.parseFloat(strArr[2]);
	float roi_focus = Float.parseFloat(strArr[3]);
	int no_contours = Integer.parseInt(strArr[4]);
	
	// Initialize Loop-Variables
	int contour = 0;
	int enclosing = 0;
	int feature = 0;
	
	// Define the number of Enclosings/Features
	int no_enclosings = 6;
	int no_features = 5;
	
	// Initialize 2D-Array
	Float[][] str2DArray = new Float[no_contours][no_enclosings * no_features];
	
	// Loop through Raspi info list and fill the 2D-Array
	for(int i=6; i < strArr.length; i++) {
		// Switch to next Contour when all features are looped through
		if (feature >= no_features) {
			contour++;
			feature = 0;
		}
		
		// Switch to next Enclosing when all contours are looped through
		if (contour >= no_contours) {
			enclosing++;
			contour = 0;
			i++;
		}
		
		// Fill the 2D-Array
		str2DArray[contour][enclosing*(no_features) + feature] = Float.parseFloat(strArr[i]);
		
		// Increment the feature count
		feature++;			
	}
	
	return str2DArray;
}
```

### Visualisierung 2D-Array

Wie von der 5. Zahl von links (Zahl links neben dem Wort contour) abgelesen werden kann, wurden auf dem Bild acht Konturen gefunden. Das zurückgegebene Array besitzt dementsprechend 8 Reihen und 30 Spalten (5 Features mal 6 Umhüllungen):

![2DArray](https://user-images.githubusercontent.com/72540369/104595214-8c988b80-5672-11eb-92f6-f7ad1686846c.PNG)

Im 2D-Array entspricht der erste Index der Zeile/Kontur und der zweite der Spalte/Feature.

### Skalierung der Werte

Normalerweise werden alle Features (ausser Fokus und Anz. Punkte) in Pixeln gemessen. Somit sind die Ergebnisse stark abhängig von der Grösse/Auflösung des Bildes. Um die Werte robuster zu machen, werden sie skaliert.

Alle Werte des Suchbereichs wurden durch die entsprechenden Werte des gesamten Bildes dividiert und alle Werte der Konturen durch die des Suchbereichs. Aus diesem Grund bewegen sich die Features meistens zwischen 0 und 1.

Soll also z.B. das aufgenommene Bild validiert werden, so kann man überprüfen, ob die Position X und Y des ROI's ca. 0.5 entsprechen und die Fläche ca. 0.25. Das ROI befindet sich somit in der Mitte des Bildes und nimmt einen Viertel der Fläche des gesamten Bildes ein.



