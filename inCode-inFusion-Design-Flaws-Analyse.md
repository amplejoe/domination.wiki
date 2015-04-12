Das Kern-Package des Spiels, das die meisten und größten Klassen beinhaltet ist `net.yura.domination`. 
Es beinhaltet einige weitere Packages, wobei die umfassendsten `engine`, `ui` und `mobile` sind. 
Laut inCode stecken in diesen drei Packages schon ein Großteil der Designfehler:

**God Class**    
Class uses many attributes from external classes, directly or via accessor methods

**QD**    
Quality Deficit

**Blob**    
large & complex (blob) operation

**Data Class**    
public data of class seemingly only used locally

**Message Chains**   
Methode benutzt ein Objekt um ein anderes anzusprechen usw.

**Intensive Coupling**   
Class calls a large # of methods from one or a few external classes

**Feature Envy**   
The method heavily uses data from one or more external classes, directly or via accessor operations

**Data Clumps**   
The method has a long parameter list, and its signature or a significant fragment thereof is duplicated by other methods.

**[Package]**    
`net.yura.domination.engine` (QD: 118.8, src, src_swing):

    [Classes]                          [Methods]
    Risk        = God Class         -> inGameParser     = Blob, intensive Coupling
                                    -> noGameParser     = Blob
                                    -> processFromUI    = Blob
    RiskUtil    = God Class         -> loadInfo         = Blob

    [Contained Package 1]
    net.yura.domination.engine.ai (QD: 4.2):
    [Classes]                          [Methods]
    AITest                          -> findAttackableTerritory = Feature Envy
    AIManager                       -> Intensive Coupling
        [Contained Package 1]
        net.yura.domination.engine.ai.logic (QD: 132):
        [Classes]                          [Methods]
        AIDomination    = God Class     -> getRoll                 = Message Chains
                                        -> eliminate               = Blob, Data Clumps
                                        -> lastAttacks             = Blob, Data Clumps
                                        -> plan                    = Blob
                                        -> findTargetContinents    = Blob
                                        -> getGameState            = Blob
                                        -> searchTargets           = Blob
                                        -> scoreCountry            = Feature Envy
                                        -> planObjective           = Data Clumps
        AIMission                       -> isTargetMoot            = Message Chains
        AICapital                       -> getBattleWon            = Feature Envy
                                        -> planCapitalMove         = Data Clumps
            
    [Contained Package 2]
    net.yura.domination.engine.core (QD: 95.4)
    [Classes]                          [Methods]
    RiskGame        = God Class     -> loadMap     = Blob
                                    -> loadCards   = Blob
                                    -> setMapfile  = Blob
                                    -> battle      = Blob
    Mission         = Data Class
    
    [Contained Package 3]
    net.yura.domination.engine.guishared (QD: 145.8)
    [Classes]                          [Methods]
    PicturePanel    = God Class     -> drawArmies          = Blob,  Message Chains
                                    -> repaintCountries    = Blob, Sibling Duplication (net.yura.domination.mobile: PicturePanel -> repaintCountries) 
                                    -> makeArrow           = Blob, Sibling Duplication (net.yura.domination.mobile: PicturePanel -> makeArrow) 
                                    -> memoryLoad          = Blob
    StatsPanel                      -> repaintStats        = Blob      
    BrowserLauncher                 -> openURL             = Blob
    CountryImage    = Data Class
    
    [Contained Package 4]
    net.yura.domination.mapstore (QD: 62.2)
    [Classes]                          [Methods]
    MapChooser      = God Class     -> actionPerformed    = Blob
                                    -> createMap          = Feature Envy 
    Map             = Data Class        
    Category        = Data Class

**[Package]**   
`net.yura.domination.ui` (src_swing):

    [Contained Package 1]
    net.yura.domination.ui.swinggui (QD: 50):
    [Classes]                          [Methods]
    SwingRiskAdapter                -> needInput         = Message Chains
    GameTab                         -> actionPerformed   = Blob 
    SwingGUIPanel   = God Class     -> constructor       = Blob
                                    -> keyPressed        = external duplicate (net.yura.domination.ui.simplegui: CommandKeyAdapter->keyPressed)        

    [Contained Package 2]
    net.yura.domination.ui.flashgui (QD: 67):
    [Classes]                          [Methods]
    GameFrame                       -> getArmiesLeftText   = Message Chains
                                    -> needInput           = Blob
    NewGameFrame                    -> actionPerformed     = Blob
    CardPanel                       -> constructor         = Blob
    MainMenu                        -> activateButton      = Blob
    MyColor         = Data Class        
    playerPanel     = Data Class
        
    [Contained Package 3]
    net.yura.domination.ui.simplegui (QD: 12):
    [Classes]                          [Methods]
    RiskGUI                         -> initGUI     = External Duplication (net.yura.domination.mobile.simplegui: RiskGUI->initGUI)
    
    [Contained Package 4]
    net.yura.domination.ui.increment1gui (QD: 2.4):
    [Classes]                          [Methods]
    Increment1Frame                 -> initGUI     = External Duplication (net.yura.domination.ui.simplegui: RiskGUI->initGUI)
    
    [Contained Package 5]
    net.yura.domination.lobby.client (QD: 4.6):
    [Classes]                          [Methods]
    RiskMapListCellRenderer         -> getListCellRendererComponent    = Data Clumps
    RiskMap    = Data Class

**[Package]**   											 
`net.yura.domination.mobile` (QD: 96.8, src_android):

    [Classes]                          [Methods]
    PicturePanel    = God Class     -> repaintCountries    = Blob, Sibling Duplication (net.yura.domination.engine.guishared: PicturePanel -> repaintCountries) 
                                    -> makeArrow           = Sibling Duplication (net.yura.domination.engine.guishared: PicturePanel -> makeArrow) 
    CountryImage    = Data Class
    Polygon         = Data Class 
    
    [Contained Package 1]
    net.yura.domination.mobile.flashgui (QD: 121.2):
    [Classes]                           [Methods]
    GameActivity         = God Class -> getArmiesLeftText    = Message Chains        (GameActivity in net.yura.domination.android also = God Class)
                                     -> actionPerformed      = Blob
                                     -> needInput            = Blob 
    GameSetup                        -> actionPerformed      = Blob
    BattleDialog                     -> paintComponent       = Blob
    MiniFlashRiskAdapter = God Class
        
    [Contained Package 2]
    net.yura.domination.mobile.simplegui (QD: 2.4):
    [Classes]                          [Methods]
    GameFrame                       -> initGUI     = External Duplication (net.yura.domination.ui.simplegui: RiskGUI->initGUI)

Weitere Designfehler sind in kleineren Packages, z.B. `net.yura.domination.tools` & `collisionphysics` zu finden:

**[Package]**   
`net.yura.domination.tools` (src_swing):

    [Contained Package 1]
    net.yura.domination.tools.mapeditor (QD: 127.2)
    [Classes]                          [Methods]
    MapEditor       = God Class     -> actionPerformed               = Blob
                                    -> buildMapFile                  = Blob
    MissionsListModel               -> edit                          = Feature Envy
    MapEditorPanel  = God Class     -> contains                      = Feature Envy 
                                    -> drawCountries                 = Blob 
    MapsTools                       -> publish                       = Feature Envy
    MapEditorViews                  -> getListCellRendererComponent  = Data Clumps

**[Package]**    
`collisionphysics` (QD: 33.6, src):
    
    collisionphysics (QD: 33.6):
    [Classes]                          [Methods]
    CollisionPhysics                -> pointIntersects[Line/Polygon/Segment/...] = Data Clumps 	

