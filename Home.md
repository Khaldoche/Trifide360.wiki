::: titlepage
**Plan de Documentation Technique**\
Architecture Trifide 360\
Plateforme Géomatique Professionnelle\

  ------------------- ----------------------------
  **Technologie:**    C# / WPF / Unity
  **Domaine:**        Géomatique, SIG, Arpentage
  **Architecture:**   Multi-processus avec IPC
  **Version:**        2.0.5
  **Date:**           2025-08-27
  ------------------- ----------------------------

Plan structurel pour documentation complète\
:::

# Introduction et Vue d'Ensemble

## Objectifs du Document

- **Public cible** : Développeurs, architectes logiciel, équipes de
  maintenance

- **Niveau technique** : Documentation technique approfondie avec
  exemples de code

- **Périmètre** : Architecture complète du logiciel Trifide 360

## Description Générale du Logiciel

- **Positionnement** : Plateforme géomatique professionnelle intégrée

- **Technologies principales** :

  - WPF avec Syncfusion UI Framework

  - ArcGIS Runtime SDK pour cartographie

  - Unity Engine pour visualisation 3D

  - GISMind - Bibliothèque géométrique personnalisée

- **Domaines d'application** : Arpentage, topographie, cartographie
  mobile, traitement de nuages de points

# Grandes Fonctionnalités Métier

## Gestion des Données Géospatiales

### Import/Export Multi-Formats

- **Formats supportés** : Shapefile, LAS/LAZ, CSV, MX (Mobile Mapping),
  E57

- **Validation automatique** : Contrôle de cohérence des données

- **Correction automatique** : Régénération d'ID, correction de
  chaînages

### Gestion des Systèmes de Projection

- **Projections supportées** : WGS84, NAD83(CSRS), UTM, MTM

- **Transformations** : Reprojection temps réel

- **Datum verticaux** : CGVD2013, CGVD28 (versions multiples)

## Visualisation Cartographique

### Rendu 2D Multi-Couches

- **Couches organisées** : Points, lignes, GPS, création temps réel

- **Symbologie dynamique** : Renderers personnalisés par type

- **Interaction avancée** : Sélection, zoom, mesures interactives

## Visualisation 3D et Panoramas

### Intégration Unity

- **Communication IPC** : TCP + Memory-Mapped Files (60 FPS)

- **Navigation panoramique** : Temps réel avec géolocalisation

- **Nuages de points** : Traitement et visualisation LiDAR

## Création et Édition Interactive

### Outils de Création

- **Géométries** : Points, lignes, polygones avec validation

- **Sources multiples** : Carte, panorama, nuage de points

- **Édition d'attributs** : Avec contraintes et validation

## Gestion de Projets

### Persistance et Configuration

- **États complets** : Sauvegarde/restauration projets

- **Historique** : Fichiers récents avec métadonnées

- **Interface** : Docking manager personnalisable

# Structure du Code Source

## Organisation des Fichiers

``` {.bash language="bash" caption="Structure des répertoires"}
Trifide/
├── Main.xaml.cs          (7000+ lignes) - Contrôleur principal
├── App.xaml.cs           (200 lignes) - Point d'entrée et licensing
├── GISMind/
│   ├── Geometry/
│   │   ├── Geometry.cs   - Classe de base géométrique
│   │   ├── Point.cs      - Géométrie point 3D
│   │   ├── Polyline.cs   - Géométrie polyligne
│   │   ├── Polygon.cs    - Géométrie polygone
│   │   └── MultiPatch.cs - Géométries complexes
│   ├── GIS/             - Utilitaires SIG
│   └── Mathematics/     - Calculs géodésiques
├── Scripts/             - Utilitaires et helpers
├── Dialogs/            - Fenêtres modales
├── Controls/           - Contrôles personnalisés
└── Resources/          - Ressources et traductions
```

## Responsabilités par Fichier

Main.xaml.cs

:   Interface principale, orchestration générale, gestionnaires
    d'événements

Geometry.cs

:   Classes de base géométriques avec opérateurs surchargés

App.xaml.cs

:   Configuration globale, thèmes, licensing, démarrage

Extension.cs

:   Méthodes d'extension et utilitaires

NumberConverter.cs

:   Conversions numériques pour formats DBF

## Dépendances Externes Critiques

  **Composant**    **Version**    **Usage**
  ---------------- -------------- ---------------------------------
  Syncfusion UI    Commerciale    Framework interface utilisateur
  ArcGIS Runtime   SDK licencié   Rendu cartographique
  NLog             Open source    Système de logging
  Unity Engine     Intégration    Visualisation 3D et panoramas

  : Dépendances externes principales

# Mapping Fonctionnalités → Code C#

## Chargement de Fichiers

  **Action Utilisateur**   **Méthode C#**                  **Traitement**
  ------------------------ ------------------------------- --------------------------------------------
  Ouvrir fichier menu      `MnuOpenFile_Click()`           `AddFile() → LoadShapeFile()`
  Drag & Drop              `DockSolutionExplorer_Drop()`   `AddFile() → ProcessDirectory()`
  Fichier Shapefile        `LoadShapeFile()`               `ShapeFileReader.Read() → DrawShapeFile()`
  Fichiers points          `ParallelAddData()`             `Reader.ToData() → FeatureTables`
  Mobile Mapping           `AddMXData()`                   `MXReader.Read() → GPS tracking`
                                                           

  : Mapping chargement de fichiers

## Visualisation Cartographique

  **Fonctionnalité**   **Méthode C#**        **Composant ArcGIS**
  -------------------- --------------------- -----------------------------
  Affichage carte      `DrawShapeFile()`     `GraphicsOverlay`
  Symbologie           `CreateRenderer()`    `UniqueValueRenderer`
  Sélection            `Map_Click()`         `IdentifyLayersAsync()`
  Zoom étendue         `ctxZoomTo_Click()`   `MapView.SetViewpoint()`
  Mesures              `ShowMeasure()`       `GeometryEngine.Distance()`
                                             

  : Mapping visualisation cartographique

## Édition Interactive

  **Action**    **Séquence de Méthodes**                                                                       **Résultat**
  ------------- ---------------------------------------------------------------------------------------------- --------------------
  Créer point   `BtnCreatePoint_Click() → BtnCreateShapePosition_Click() → BtnCreateShapeAddFeature_Click()`   Feature ajouté
  Créer ligne   `BtnCreateLine_Click() → Vertex management → BtnCreateShapeAddFeature_Click()`                 Polyline créée
  Validation    `Form validation → FeatureTable.Add()`                                                         Données persistées
                                                                                                               

  : Mapping édition interactive

## Navigation 3D/Panorama

  **Action**           **Méthode**                     **Communication**
  -------------------- ------------------------------- -------------------------------
  Navigation suivant   `BtnCameraNavNext_Click()`      `LoadPanorama() → TCP`
  Changement angle     `ChangeViewAngle()`             `PictureMarkerSymbol.Angle`
  Mesure 3D            `MnuToolMeasurePoint_Click()`   `Communication.SendMessage()`
  Position GPS         GPS tracking                    `MapView update`
                                                       

  : Mapping navigation 3D

# Flux de Données

## Pipeline Principal de Chargement

``` {caption="Flux de données simplifié"}
Fichier Source 
    → Reader spécialisé 
    → Validation/Parsing 
    → Geometry Objects (GISMind) 
    → Feature Tables (ArcGIS) 
    → Graphics Overlays 
    → Map Display
```

## Pipeline d'Édition

``` {caption="Flux d'édition"}
User Input 
    → Form Validation 
    → Feature Creation 
    → Table Update 
    → Map Refresh 
    → Optional Persistence
```

## Communication Inter-Processus

``` {caption="Architecture IPC"}
WPF Main Process ←→ TCP Commands ←→ Unity Process
        ↓                              ↓
Memory-Mapped Files (60 FPS) ←→ Shared Data Structure
        ↓
    Geometric Data, Matrices, Positions
```

# Hiérarchie des Classes

## Classes Géométriques (GISMind.Geometry)

``` {caption="Hiérarchie géométrique"}
Geometry (classe de base)
├── Point (x, y, z, m) + opérateurs surchargés
├── Polyline (List<Point>, parts) + IsClosed, Length
├── Polygon (List<Polyline>) + IsGeometryValid
├── MultiPoint (List<Point>) + enveloppe
└── MultiPatch (List<Polygon>) + types de surfaces
```

## Classes de Données

``` {caption="Hiérarchie des données"}
FeatureTable (base ArcGIS)
├── ShapeFile + symbology + editing capabilities
├── LayerData + projection info + styling
└── Data (survey points) + validation + error handling
```

## Classes Interface Utilisateur

``` {caption="Hiérarchie interface"}
Main (Window principale - 7000+ lignes)
├── Communication (TCP/MMF vers Unity)
├── MXReader (Mobile Mapping data)
├── FileReaders (Shapefile, LAS, CSV...)
└── ViewModels (MVVM partiel)
    ├── PropertiesViewModel
    ├── FilePropertyViewModel
    └── SymbologyViewModel
```

# Communication Inter-Modules

## WPF ↔ ArcGIS Runtime

Interface

:   Directe via SDK, pas d'abstraction

Pont de données

:   FeatureTables comme structures intermédiaires

Mise à jour

:   Event-driven avec refresh automatique

Performance

:   Optimisé pour grandes quantités de données

## WPF ↔ Unity Engine

TCP Sockets

:   Commandes et messages structurés

Memory-Mapped Files

:   Données temps réel à 60 FPS

Protocol

:   CommEnums avec types de messages définis

Synchronisation

:   Timer 16ms pour maintenir la fréquence

## Communication Interne

Pattern Observer

:   Notifications via événements C#

Event Handlers

:   Gestion interactions utilisateur

Couplage direct

:   Appels de méthodes (problème identifié)

Collections observables

:   Synchronisation automatique UI-données

# Catalogue Exhaustif des Classes

## Classes Principales (Main Assembly)

### Main (Main.xaml.cs)

**Responsabilité** : Contrôleur principal de l'application\
**Taille** : 7000+ lignes\
**Méthodes publiques principales** :

- `AddPreviewPoint(MapPoint)` - Aperçu création géométrie

- `ChangeViewAngle(double)` - Rotation FOV caméra

- `ShowMeasure(Geometry)` - Affichage résultats mesure

- `LoadPanorama(Panorama)` - Chargement panorama Unity

- `SaveDockingManagerState()` - Persistance interface

### App (App.xaml.cs)

**Responsabilité** : Configuration globale et démarrage\
**Méthodes clés** :

- `OnStartup()` - Initialisation, licensing

- `ChangeTheme(Uri)` - Gestion thèmes dynamiques

- `SetLanguageDictionary()` - Internationalisation

### Communication

**Responsabilité** : Interface avec Unity Engine\
**Protocoles** : TCP + Memory-Mapped Files\
**Fréquence** : Messages à 60 FPS

## Classes Géométriques (GISMind.Geometry)

### Geometry (Base)

**Propriétés communes** :

    public ShapeType Type;
    public ShapeGroup Group; 
    public int featureLength;

### Point

**Propriétés spécialisées** :

    public double x, y, z, m;
    public double latitude, longitude, altitude;
    public Point Normal { get; } // Vector normalisé

**Opérateurs surchargés** : +, -, \*, ==, !=\
**Conversions implicites** : Vector3D, MapPoint, Point3D

### Polyline

**Collections** :

    public List<Point> points;
    public List<int> parts;
    public string layer;
    public int? chain;

**Propriétés calculées** :

- `bool IsClosed` - Vérifie fermeture géométrique

- `double Length` - Longueur totale calculée

- `bool IsInnerRing` - Détection orientation (clockwise)

## Classes Utilitaires

### NumberConverter

**Rôle** : Gestion formats numériques DBF\
**Contraintes** : 18 caractères ASCII maximum\
**Méthodes** : Conversion double ↔ string avec précision contrôlée

### Extension

**Extensions BinaryReader** :

    public static int ReadInt32BigEndian(this BinaryReader reader)

# Inventaire Détaillé des Méthodes

## Main.xaml.cs - Région Methods

### Méthodes Publiques (15 méthodes)

  **Méthode**                   **Description**
  ----------------------------- --------------------------------------------------
  `AddPreviewPoint(MapPoint)`   Ajout point de prévisualisation lors de création
  `ChangeViewAngle(double)`     Modification angle champ de vision caméra
  `ShowMap()`                   Activation fenêtre cartographique
  `ShowMeasure(Geometry)`       Affichage résultats de mesure avec calculs
  `HidePointCloud()`            Masquage du nuage de points
  `LoadQueuedPanorama()`        Chargement panorama en file d'attente
  `LoadLastPanorama()`          Navigation panorama précédent
  `LoadNextPanorama()`          Navigation panorama suivant
  `IsVersionUpToDate()`         Vérification version logicielle
  `IsConnected()`               Test connectivité réseau
  `SaveDockingManagerState()`   Sauvegarde configuration interface
  `LoadDockingManagerState()`   Restauration configuration interface
  `GiveFocusToUnity()`          Transfert focus vers composant Unity
                                

  : Méthodes publiques principales

### Méthodes Privées Critiques (35+ méthodes)

  **Méthode**                                  **Fonction**
  -------------------------------------------- ----------------------------------------------
  `AddFile(string, bool)`                      Ajout fichier au projet avec validation
  `AddLine(Polyline3D, SpatialReference)`      Création ligne sur carte ArcGIS
  `AddPoint(string, string, double, double)`   Ajout point géoréférencé
  `ParallelAddData(File)`                      Chargement parallèle données massives
  `LoadShapeFile(File)`                        Chargement fichier Shapefile complet
  `DrawShapeFile(ShapeFile)`                   Rendu graphique sur carte
  `CreateRenderer(GeometryType, Color)`        Création renderer ArcGIS
  `DrawLineWorks()`                            Génération linéaires à partir points
  `LoadPanorama(Panorama)`                     Chargement panorama avec communication Unity
  `FlashTextBox(Control)`                      Animation erreur validation
  `IsValidDouble(string)`                      Validation format numérique
  `ProcessDirectory(string)`                   Traitement récursif répertoires
  `ClearShapeFileSelection()`                  Nettoyage sélections cartographiques
  `CountNumberOfSelectedElement()`             Comptage éléments sélectionnés
  `SetInternetObjectOnOrOff(bool)`             Gestion état connectivité UI
                                               

  : Méthodes privées essentielles

## Classes Geometry - Méthodes Principales

### Point

- `Distance(Point)` - Calcul distance euclidienne 3D

- `Equals(object)` - Comparaison précise coordonnées

- `ToString()` - Formatage (x, y, z) avec 3 décimales

- `SetFeatureLength()` - Calcul taille selon type

### Polyline

- `Add(Point)` - Ajout vertex avec mise à jour enveloppe

- `InsertAt(Point, int)` - Insertion vertex avec gestion parts

- `Clear()` - Nettoyage complet géométrie

- `GetFirst()/GetLast()` - Accès vertices critiques

- `ToMapPoints()` - Conversion vers format ArcGIS

# Patterns et Anti-Patterns Identifiés

## Patterns Architecturaux Utilisés

### Observer Pattern

- **Implementation** : Events C# pour notifications UI

- **Usage** : CollectionChanged, PropertyChanged

- **Avantage** : Découplage partiel UI-données

### Factory Pattern

- **Implementation** : `CreateRenderer()` pour ArcGIS

- **Usage** : Création de renderers selon géométrie

- **Avantage** : Centralisation logique création

### Strategy Pattern

- **Implementation** : Readers différents par format

- **Usage** : ShapeFileReader, LASReader, MXReader

- **Avantage** : Extensibilité pour nouveaux formats

## Anti-Patterns Critiques Identifiés

### God Object

- **Problème** : Classe Main de 7000+ lignes

- **Impact** : Maintenance difficile, tests complexes

- **Refactoring** : Décomposition en services spécialisés

### Tight Coupling

- **Problème** : UI directement couplée à ArcGIS/Syncfusion

- **Impact** : Migration technologique impossible

- **Solution** : Couches d'abstraction

### Monolithic Constructor

- **Problème** : Main() constructor de 500+ lignes

- **Impact** : Démarrage lent, debugging complexe

- **Solution** : Initialisation modulaire

# Recommandations Architecturales

## Refactoring Prioritaire

### Décomposition de la Classe Main

``` {caption="Architecture proposée"}
Main (Controller léger)
├── MapService (Gestion cartographique)
├── FileService (Import/Export)
├── Unity3DService (Communication 3D)
├── ProjectService (Gestion projets)
└── UIService (Interactions interface)
```

### Implémentation MVVM Complète

- **ViewModels** : Logique métier découplée

- **Commands** : Actions utilisateur encapsulées

- **Data Binding** : Synchronisation automatique

## Amélioration Communication

### Abstraction Couche Unity

``` {caption="Interface proposée"}
public interface I3DVisualizationService {
    Task LoadPanorama(PanoramaData data);
    Task SendCommand(Command3D command);
    event EventHandler<MeasureResult> MeasureCompleted;
}
```

### Protocol Standardisé IPC

- **Messages typés** : Sérialisation JSON/Binary

- **Gestion d'erreurs** : Retry logic, timeouts

- **Performance** : Compression données volumineuses

## Architecture Cible

### Clean Architecture

``` {caption="Couches proposées"}
Presentation Layer (WPF Views)
    ↓
Application Layer (Use Cases)
    ↓  
Domain Layer (Business Logic)
    ↓
Infrastructure Layer (Data Access, External Services)
```

Cette documentation fournit une base complète pour comprendre et
maintenir l'architecture complexe de Trifide 360, tout en identifiant
les axes d'amélioration prioritaires.
