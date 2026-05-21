---
title: Building/Landmark
image: "*test*"
layout:
  - type: header
    text: Generic
    above: Type
  - type: columns
    keys:
      [
        Parent Location,
        Construction Date,
        Date That It Became A Ruin,
        Ruler / Owner,
        Owning Organization(s),
        Alternate Name(s),
        Organizations Contesting Ownership,
        Additional Rulers / Owners,
        Owning Rank
      ]
  - type: header
    text: Room
    above: Including Vehicle
  - type: columns
    keys: [ Including Vehicle, Connected Rooms ]
tags: [ building ]
Type: >
  <select name="Building/Landmark" id="Building/Landmark">
    <option value=" "> </option>
    <option value="Abbey">Abbey</option>
    <option value="Acropolis / Citadel">Acropolis / Citadel</option>
    <option value="Airport">Airport</option>
    <option value="Alleyway">Alleyway</option>
    <option value="Allotment">Allotment</option>
    <option value="Amphitheatre">Amphitheatre</option>
    <option value="Apartment">Apartment</option>
    <option value="Apartment Building / Tenent">Apartment Building / Tenent</option>
    <option value="Apothecary">Apothecary</option>
    <option value="Aqueduct">Aqueduct</option>
    <option value="Arcade">Arcade</option>
    <option value="Architectural Element, Catwalk">Architectural Element, Catwalk</option>
    <option value="Architectural Element, Dungeon">Architectural Element, Dungeon</option>
    <option value="Architectural Element, Entrance / Entryway">Architectural Element, Entrance / Entryway</option>
    <option value="Architectural Element, Gallery">Architectural Element, Gallery</option>
    <option value="Architectural Element, Rooftop">Architectural Element, Rooftop</option>
    <option value="Archive">Archive</option>
    <option value="Archway / Triumphal Arch">Archway / Triumphal Arch</option>
    <option value="Arcology / Residential Complex">Arcology / Residential Complex</option>
    <option value="Arena">Arena</option>
    <option value="Asylum">Asylum</option>
    <option value="Aviary">Aviary</option>
    <option value="Bakery">Bakery</option>
    <option value="Bank / Treasury">Bank / Treasury</option>
    <option value="Bar">Bar</option>
    <option value="Barber / Dentist / Surgery">Barber / Dentist / Surgery</option>
    <option value="Barracks">Barracks</option>
    <option value="Barrow / Burial Ground">Barrow / Burial Ground</option>
    <option value="Bathhouse">Bathhouse</option>
    <option value="Battlesite / Battlefied">Battlesite / Battlefied</option>
    <option value="Bench">Bench</option>
    <option value="Boathouse / Wharf">Boathouse / Wharf</option>
    <option value="Bookstore">Bookstore</option>
    <option value="Brewery / Winery">Brewery / Winery</option>
    <option value="Bridge">Bridge</option>
    <option value="Brothel / Whorehouse">Brothel / Whorehouse</option>
    <option value="Bunker">Bunker</option>
    <option value="Cafe / Tearoom">Cafe / Tearoom</option>
    <option value="Cairn">Cairn</option>
    <option value="Canal">Canal</option>
    <option value="Canal lock">Canal lock</option>
    <option value="Caravanseral">Caravanseral</option>
    <option value="Casino">Casino</option>
    <option value="Castle">Castle</option>
    <option value="Catacomb">Catacomb</option>
    <option value="Cathedral / Great Temple">Cathedral / Great Temple</option>
    <option value="Causeway">Causeway</option>
    <option value="Cemetary">Cemetary</option>
    <option value="Chapel">Chapel</option>
    <option value="Circus">Circus</option>
    <option value="Clinic">Clinic</option>
    <option value="Club">Club</option>
    <option value="Coffee House">Coffee House</option>
    <option value="College / Academy">College / Academy</option>
    <option value="Common Area">Common Area</option>
    <option value="Consulate">Consulate</option>
    <option value="Cottage">Cottage</option>
    <option value="Courthouse">Courthouse</option>
    <option value="Cowshed">Cowshed</option>
    <option value="Craftsman, Blacksmith / Smithy">Craftsman, Blacksmith / Smithy</option>
    <option value="Craftsman, Leatherworker">Craftsman, Leatherworker</option>
    <option value="Craftsman, Tanner">Craftsman, Tanner</option>
    <option value="Crypt">Crypt</option>
    <option value="Customs House">Customs House</option>
    <option value="Dam">Dam</option>
    <option value="Danceclub">Danceclub</option>
    <option value="Datacenter">Datacenter</option>
    <option value="Dojo">Dojo</option>
    <option value="Dungeon">Dungeon</option>
    <option value="Embassy">Embassy</option>
    <option value="Estate">Estate</option>
    <option value="Factory">Factory</option>
    <option value="Footpath">Footpath</option>
    <option value="Fort">Fort</option>
    <option value="Fortress">Fortress</option>
    <option value="Forum">Forum</option>
    <option value="Fountain">Fountain</option>
    <option value="Garage">Garage</option>
    <option value="Garden">Garden</option>
    <option value="Gatehouse">Gatehouse</option>
    <option value="Gazebo / Bandstand">Gazebo / Bandstand</option>
    <option value="General Store">General Store</option>
    <option value="Geographic Feature">Geographic Feature</option>
    <option value="Government Complex">Government Complex</option>
    <option value="Graveyard">Graveyard</option>
    <option value="Great Hall">Great Hall</option>
    <option value="Guard Post / House">Guard Post / House</option>
    <option value="Guildhall">Guildhall</option>
    <option value="Gym">Gym</option>
    <option value="Hanger, Massive">Hanger, Massive</option>
    <option value="Harbor">Harbor</option>
    <option value="Hideout">Hideout</option>
    <option value="Highway">Highway</option>
    <option value="Hospital">Hospital</option>
    <option value="Hospitality, Camping">Hospitality, Camping</option>
    <option value="Hospitality, Hotel">Hospitality, Hotel</option>
    <option value="Hospitality, Motel">Hospitality, Motel</option>
    <option value="Hospitality, Resort">Hospitality, Resort</option>
    <option value="Hospitality, Spa">Hospitality, Spa</option>
    <option value="House">House</option>
    <option value="House, Large">House, Large</option>
    <option value="Hut">Hut</option>
    <option value="Hydroponics / Agriculturial Complex">Hydroponics / Agriculturial Complex</option>
    <option value="Inn">Inn</option>
    <option value="Jeweler">Jeweler</option>
    <option value="Keep">Keep</option>
    <option value="Kiosk / Small Store">Kiosk / Small Store</option>
    <option value="Laboratory">Laboratory</option>
    <option value="Laboratory, Magical">Laboratory, Magical</option>
    <option value="Lair">Lair</option>
    <option value="Landing Pad">Landing Pad</option>
    <option value="Lighthouse">Lighthouse</option>
    <option value="Lodge, Cabin">Lodge, Cabin</option>
    <option value="Manor House / Meeting Hall">Manor House / Meeting Hall</option>
    <option value="Mansion / Villa">Mansion / Villa</option>
    <option value="Manufactory">Manufactory</option>
    <option value="Marketplace">Marketplace</option>
    <option value="Megastructure, Dyson Sphere">Megastructure, Dyson Sphere</option>
    <option value="Megastructure, Land Based">Megastructure, Land Based</option>
    <option value="Megastructure, Orbital scale">Megastructure, Orbital scale</option>
    <option value="Megastructure, Planetary scale">Megastructure, Planetary scale</option>
    <option value="Megastructure, Stellar scale">Megastructure, Stellar scale</option>
    <option value="Megastructure, Trans-orbital">Megastructure, Trans-orbital</option>
    <option value="Memorial / War Memorial">Memorial / War Memorial</option>
    <option value="Military Base / Complex">Military Base / Complex</option>
    <option value="Mill">Mill</option>
    <option value="Mine">Mine</option>
    <option value="Ministry / City Hall">Ministry / City Hall</option>
    <option value="Missile Launch Facility">Missile Launch Facility</option>
    <option value="Monastary">Monastary</option>
    <option value="Monument / Statue, Large">Monument / Statue, Large</option>
    <option value="Monument, Large">Monument, Large</option>
    <option value="Museum">Museum</option>
    <option value="Natural Wonder">Natural Wonder</option>
    <option value="Observatory / Telescope">Observatory / Telescope</option>
    <option value="Office">Office</option>
    <option value="Opera House">Opera House</option>
    <option value="Orbital, Beacon / Buoy">Orbital, Beacon / Buoy</option>
    <option value="Orbital, Halo / Ringworld">Orbital, Halo / Ringworld</option>
    <option value="Orbital, Outpost">Orbital, Outpost</option>
    <option value="Orbital, Satellite">Orbital, Satellite</option>
    <option value="Orbital, Shipyard">Orbital, Shipyard</option>
    <option value="Orbital, Space Elevator">Orbital, Space Elevator</option>
    <option value="Orbital, Station">Orbital, Station</option>
    <option value="Orbital, Way/Refueling Station">Orbital, Way/Refueling Station</option>
    <option value="Orbital, Weapons Platform">Orbital, Weapons Platform</option>
    <option value="Orphanage">Orphanage</option>
    <option value="Palace">Palace</option>
    <option value="Park">Park</option>
    <option value="Parliament">Parliament</option>
    <option value="Pier">Pier</option>
    <option value="Pigsty">Pigsty</option>
    <option value="Plaza">Plaza</option>
    <option value="Police/Fire Station">Police/Fire Station</option>
    <option value="Portal">Portal</option>
    <option value="Post Office">Post Office</option>
    <option value="Power Plant">Power Plant</option>
    <option value="Prison">Prison</option>
    <option value="Prison Camp">Prison Camp</option>
    <option value="Pub / Tavern / Restaurant">Pub / Tavern / Restaurant</option>
    <option value="Public Hall / House">Public Hall / House</option>
    <option value="Quarry">Quarry</option>
    <option value="Racing Track / Hippodrome">Racing Track / Hippodrome</option>
    <option value="Railroad">Railroad</option>
    <option value="Refinery / Industrial Complex">Refinery / Industrial Complex</option>
    <option value="Reliquary">Reliquary</option>
    <option value="Reservior">Reservior</option>
    <option value="Retirement Home">Retirement Home</option>
    <option value="Road">Road</option>
    <option value="Room, Animal, Apiary">Room, Animal, Apiary</option>
    <option value="Room, Animal, Aquarium">Room, Animal, Aquarium</option>
    <option value="Room, Animal, Aviary">Room, Animal, Aviary</option>
    <option value="Room, Animal, Dovecot">Room, Animal, Dovecot</option>
    <option value="Room, Animal, Enclosure">Room, Animal, Enclosure</option>
    <option value="Room, Animal, Insect Room">Room, Animal, Insect Room</option>
    <option value="Room, Animal, Menagerie">Room, Animal, Menagerie</option>
    <option value="Room, Animal, Pen">Room, Animal, Pen</option>
    <option value="Room, Animal, Stable">Room, Animal, Stable</option>
    <option value="Room, Animal, Tackroom">Room, Animal, Tackroom</option>
    <option value="Room, Chamber, Council">Room, Chamber, Council</option>
    <option value="Room, Chamber, Execution">Room, Chamber, Execution</option>
    <option value="Room, Chamber, Teleportation">Room, Chamber, Teleportation</option>
    <option value="Room, Chamber, Torture">Room, Chamber, Torture</option>
    <option value="Room, Common, Antechamber">Room, Common, Antechamber</option>
    <option value="Room, Common, Attic">Room, Common, Attic</option>
    <option value="Room, Common, Balcony">Room, Common, Balcony</option>
    <option value="Room, Common, Basement">Room, Common, Basement</option>
    <option value="Room, Common, Bathroom">Room, Common, Bathroom</option>
    <option value="Room, Common, Bedroom">Room, Common, Bathroom</option>
    <option value="Room, Common, Boiler Room">Room, Common, Boiler Room</option>
    <option value="Room, Common, Boudoir">Room, Common, Boudoir</option>
    <option value="Room, Common, Broom Closet">Room, Common, Broom Closet</option>
    <option value="Room, Common, Cellar">Room, Common, Cellar</option>
    <option value="Room, Common, Cloak Room">Room, Common, Cloak Room</option>
    <option value="Room, Common, Closet / Wardrobe">Room, Common, Closet / Wardrobe</option>
    <option value="Room, Common, Conservatory">Room, Common, Conservatory</option>
    <option value="Room, Common, Dining Room">Room, Common, Dining Room</option>
    <option value="Room, Common, Dressing Room">Room, Common, Dressing Room</option>
    <option value="Room, Common, Elevator / Lift">Room, Common, Elevator / Lift</option>
    <option value="Room, Common, Family Room">Room, Common, Family Room</option>
    <option value="Room, Common, Gameroom">Room, Common, Gameroom</option>
    <option value="Room, Common, Garage">Room, Common, Garage</option>
    <option value="Room, Common, Garderobe">Room, Common, Garderobe</option>
    <option value="Room, Common, Green Room">Room, Common, Green Room</option>
    <option value="Room, Common, Hall">Room, Common, Hall</option>
    <option value="Room, Common, Kitchen">Room, Common, Hall</option>
    <option value="Room, Common, Living Room">Room, Common, Living Room</option>
    <option value="Room, Common, Office">Room, Common, Office</option>
    <option value="Room, Common, Pantry">Room, Common, Pantry</option>
    <option value="Room, Common, Parlour">Room, Common, Parlour</option>
    <option value="Room, Common, Reception">Room, Common, Reception</option>
    <option value="Room, Common, Sauna">Room, Common, Sauna</option>
    <option value="Room, Common, Smoking Room">Room, Common, Smoking Room</option>
    <option value="Room, Common, Solar">Room, Common, Solar</option>
    <option value="Room, Common, Spa">Room, Common, Spa</option>
    <option value="Room, Common, Stairwell/Staircase">Room, Common, Stairwell/Staircase</option>
    <option value="Room, Common, Study">Room, Common, Study</option>
    <option value="Room, Common, Swimming Pool">Room, Common, Swimming Pool</option>
    <option value="Room, Common, Tea Room">Room, Common, Tea Room</option>
    <option value="Room, Common, Toilet / WC">Room, Common, Toilet / WC</option>
    <option value="Room, Common, Undercroft">Room, Common, Undercroft</option>
    <option value="Room, Common, Utility Closet">Room, Common, Utility Closet</option>
    <option value="Room, Common, Waiting Room">Room, Common, Waiting Room</option>
    <option value="Room, Common, Washing Room / Laundry">Room, Common, Washing Room / Laundry</option>
    <option value="Room, Common, Workshop">Room, Common, Workshop</option>
    <option value="Room, Conference / Meeting Room">Room, Conference / Meeting Room</option>
    <option value="Room, Corridor, Junction">Room, Corridor, Junction</option>
    <option value="Room, Corridor, Section">Room, Corridor, Section</option>
    <option value="Room, Corridor, Fork">Room, Corridor, Fork</option>
    <option value="Room, Court, Legal">Room, Court, Legal</option>
    <option value="Room, Dome, Living">Room, Dome, Living</option>
    <option value="Room, Dome, Terrarium">Room, Dome, Terrarium</option>
    <option value="Room, Education, Auditorium">Room, Education, Auditorium</option>
    <option value="Room, Education, Classroom">Room, Education, Classroom</option>
    <option value="Room, Education, Lecture Hall">Room, Education, Lecture Hall</option>
    <option value="Room, Entertainment, Arcade">Room, Entertainment, Arcade</option>
    <option value="Room, Entertainment, Games court">Room, Entertainment, Games court</option>
    <option value="Room, Entertainment, Holodeck">Room, Entertainment, Holodeck</option>
    <option value="Room, Entertainment, Ice Ring">Room, Entertainment, Ice Ring</option>
    <option value="Room, Entertainment, Playroom">Room, Entertainment, Playroom</option>
    <option value="Room, Hall, Banquet">Room, Hall, Banquet</option>
    <option value="Room, Hall, Damce">Room, Hall, Damce</option>
    <option value="Room, Hall, Mead">Room, Hall, Mead /option>
    <option value="Room, Hall, Throne Room">Room, Hall, Throne Room</option>
    <option value="Room, Lab, Alchemical">Room, Lab, Alchemical</option>
    <option value="Room, Lab, Chemistry">Room, Lab, Chemistry</option>
    <option value="Room, Lab, Scientific">Room, Lab, Scientific</option>
    <option value="Room, Medical, Apothecary">Room, Medical, Apothecary</option>
    <option value="Room, Medical, Delivery Room">Room, Medical, Delivery Room</option>
    <option value="Room, Medical, Diagnostic / Imaging">Room, Medical, Diagnostic / Imaging</option>
    <option value="Room, Medical, ER">Room, Medical, ER</option>
    <option value="Room, Medical, Examination">Room, Medical, Examination</option>
    <option value="Room, Medical, ICU">Room, Medical, ICU</option>
    <option value="Room, Medical, Laboratory">Room, Medical, Laboratory</option>
    <option value="Room, Medical, Nursery">Room, Medical, Nursery</option>
    <option value="Room, Medical, Recovery Room">Room, Medical, Recovery Room</option>
    <option value="Room, Medical, Surgical Theatre">Room, Medical, Surgical Theatre</option>
    <option value="Room, Medical, Ward">Room, Medical, Ward</option>
    <option value="Room, Military, Armoury">Room, Military, Armoury</option>
    <option value="Room, Military, Command & Control / CIC">Room, Military, Command & Control / CIC</option>
    <option value="Room, Military, Gatehouse">Room, Military, Gatehouse</option>
    <option value="Room, Military, Guardhouse">Room, Military, Guardhouse</option>
    <option value="Room, Military, Mess Hall">Room, Military, Mess Hall</option>
    <option value="Room, Military, Wall Section">Room, Military, Wall Section</option>
    <option value="Room, Military, War Room">Room, Military, War Room</option>
    <option value="Room, Natural, Cavern">Room, Natural, Cavern</option>
    <option value="Room, Outdoors, Alleyway">Room, Outdoors, Alleyway</option>
    <option value="Room, Outdoors, Allotment">Room, Outdoors, Allotment</option>
    <option value="Room, Outdoors, Court">Room, Outdoors, Court</option>
    <option value="Room, Outdoors, Courtyard">Room, Outdoors, Courtyard</option>
    <option value="Room, Outdoors, Garden">Room, Outdoors, Garden</option>
    <option value="Room, Outdoors, Greenhouse">Room, Outdoors, Garden</option>
    <option value="Room, Outdoors, Swimming Pool">Room, Outdoors, Swimming Pool</option>
    <option value="Room, Religious, Aisles">Room, Religious, Aisles</option>
    <option value="Room, Religious, Apse">Room, Religious, Apse</option>
    <option value="Room, Religious, Chancel">Room, Religious, Chancel</option>
    <option value="Room, Religious, Chapel">Room, Religious, Chapel</option>
    <option value="Room, Religious, Choir Stalls">Room, Religious, Choir Stalls</option>
    <option value="Room, Religious, Clerestory">Room, Religious, Clerestory</option>
    <option value="Room, Religious, Loft">Room, Religious, Loft</option>
    <option value="Room, Religious, Mausoleum">Room, Religious, Mausoleum</option>
    <option value="Room, Religious, Monastic Cell">Room, Religious, Monastic Cell</option>
    <option value="Room, Religious, Nave">Room, Religious, Nave</option>
    <option value="Room, Religious, Pulpit">Room, Religious, Pulpit</option>
    <option value="Room, Religious, Sanctuary">Room, Religious, Sanctuary</option>
    <option value="Room, Religious, Sanctum / Septum">Room, Religious, Sanctum / Septum</option>
    <option value="Room, Religious, Shrine">Room, Religious, Shrine</option>
    <option value="Room, Religious, Steeple">Room, Religious, Steeple</option>
    <option value="Room, Religious, Tomb">Room, Religious, Tomb</option>
    <option value="Room, Religious, Transept">Room, Religious, Transept</option>
    <option value="Room, Religious, Triforium">Room, Religious, Triforium</option>
    <option value="Room, Religious, Vestry">Room, Religious, Vestry</option>
    <option value="Room, Scientific, Laboratory">Room, Scientific, Laboratory</option>
    <option value="Room, Secret, Chamber">Room, Secret, Chamber</option>
    <option value="Room, Secret, Entry">Room, Secret, Entry</option>
    <option value="Room, Secret, Passage">Room, Secret, Passage</option>
    <option value="Room, Security, Cell">Room, Secret, Passage</option>
    <option value="Room, Security, Safe">Room, Security, Safe</option>
    <option value="Room, Security, Saferoom">Room, Security, Saferoom</option>
    <option value="Room, Security, Treasury / Treasure Room">Room, Security, Treasury / Treasure Room</option>
    <option value="Room, Security, Vault">Room, Security, Vault</option>
    <option value="Room, Ship, Armourer Citadel">Room, Ship, Armourer Citadel</option>
    <option value="Room, Ship, Armoury">Room, Ship, Armoury</option>
    <option value="Room, Ship, Bilge">Room, Ship, Bilge</option>
    <option value="Room, Ship, Bridge">Room, Ship, Bridge</option>
    <option value="Room, Ship, Cabin">Room, Ship, Bridge</option>
    <option value="Room, Ship, Cannon / Gun Deck">Room, Ship, Cannon / Gun Deck</option>
    <option value="Room, Ship, Deck">Room, Ship, Deck</option>
    <option value="Room, Ship, Engine Room">Room, Ship, Engine Room</option>
    <option value="Room, Ship, Fire Room">Room, Ship, Fire Room</option>
    <option value="Room, Ship, Flying Bridge">Room, Ship, Fire Room</option>
    <option value="Room, Ship, Forecastle">Room, Ship, Forecastle</option>
    <option value="Room, Ship, Galley">Room, Ship, Galley</option>
    <option value="Room, Ship, Gangway">Room, Ship, Gangway</option>
    <option value="Room, Ship, Gunroom">Room, Ship, Gunroom</option>
    <option value="Room, Ship, Hold">Room, Ship, Hold</option>
    <option value="Room, Ship, Magazine">Room, Ship, Magazine</option>
    <option value="Room, Ship, Maproom">Room, Ship, Maproom</option>
    <option value="Room, Ship, Operations">Room, Ship, Operations</option>
    <option value="Room, Ship, Prominade">Room, Ship, Prominade</option>
    <option value="Room, Ship, Quarters, Captain">Room, Ship, Quarters, Captain</option>
    <option value="Room, Ship, Quarters, Crew">Room, Ship, Quarters, Crew</option>
    <option value="Room, Ship, Quarters, Officer">Room, Ship, Quarters, Officer</option>
    <option value="Room, Ship, Saferoom">Room, Ship, Saferoom</option>
    <option value="Room, Ship, Sickbay">Room, Ship, Sickbay</option>
    <option value="Room, Ship, Steerage">Room, Ship, Steerage</option>
    <option value="Room, Ship, Wardroom">Room, Ship, Wardroom</option>
    <option value="Room, Special, Buttery">Room, Special, Buttery</option>
    <option value="Room, Special, Counting House">Room, Special, Counting House</option>
    <option value="Room, Special, Crawlspace / Jefferies tube">Room, Special, Crawlspace / Jefferies tube</option>
    <option value="Room, Special, Crypt">Room, Special, Crypt</option>
    <option value="Room, Special, Engineering">Room, Special, Engineering</option>
    <option value="Room, Special, Forge">Room, Special, Forge</option>
    <option value="Room, Special, Furnace / Incinerator">Room, Special, Furnace / Incinerator</option>
    <option value="Room, Special, Ice House">Room, Special, Furnace / Incinerator</option>
    <option value="Room, Special, Observatory">Room, Special, Observatory</option>
    <option value="Room, Special, Oratory / Solar">Room, Special, Observatory</option>
    <option value="Room, Special, Postroom">Room, Special, Postroom</option>
    <option value="Room, Special, Scullery">Room, Special, Scullery</option>
    <option value="Room, Special, Server Room">Room, Special, Server Room</option>
    <option value="Room, Special, Trophies Room">Room, Special, Trophies Room</option>
    <option value="Room, Storage, Freezer">Room, Storage, Freezer</option>
    <option value="Room, Storage, Loading Bay">Room, Storage, Loading Bay</option>
    <option value="Room, Storage, Other">Room, Storage, Other</option>
    <option value="Room, Storage, Warehouse">Room, Storage, Warehouse</option>
    <option value="Room, Studio, Art">Room, Studio, Art</option>
    <option value="Room, Studio, Film">Room, Studio, Film</option>
    <option value="Room, Studio, Music">Room, Studio, Music</option>
    <option value="Room, Studio, Other">Room, Studio, Other</option>
    <option value="Room, Theatre, Box">Room, Theatre, Box</option>
    <option value="Room, Theatre, Hall">Room, Theatre, Hall</option>
    <option value="Room, Theatre, Home">Room, Theatre, Home</option>
    <option value="Room, Theatre, Stage">Room, Theatre, Stage</option>
    <option value="Room, Tower, Clock">Room, Tower, Clock</option>
    <option value="Room, Tower, Other">Room, Tower, Other</option>
    <option value="Room, Tower, Wizard">Room, Tower, Wizard</option>
    <option value="Room, Training, Gym">Room, Training, Gym</option>
    <option value="Room, Training, Sparring">Room, Training, Sparring</option>
    <option value="Ruins">Ruins</option>
    <option value="School">School</option>
    <option value="Seaport">Seaport</option>
    <option value="Sewer, Network">Sewer, Network</option>
    <option value="Sewer, section">Sewer, section</option>
    <option value="Shed">Shed</option>
    <option value="Sheepfold">Sheepfold</option>
    <option value="Shelter">Shelter</option>
    <option value="Shop, Cobbler">Shop, Cobbler</option>
    <option value="Shop, Generic">Shop, Generic</option>
    <option value="Shop, Magic">Shop, Magic</option>
    <option value="Shop, Tailor">Shop, Tailor</option>
    <option value="Shopping Mall / Commerical Complex">Shopping Mall / Commerical Complex</option>
    <option value="Shrine">Shrine</option>
    <option value="Skyscraper">Skyscraper</option>
    <option value="Slaugherhouse">Slaugherhouse</option>
    <option value="Smelter">Smelter</option>
    <option value="Spaceport">Spaceport</option>
    <option value="Spot">Spot</option>
    <option value="Stables">Stables</option>
    <option value="Stadium">Stadium</option>
    <option value="Statue">Statue</option>
    <option value="Storage House / Silo">Storage House / Silo</option>
    <option value="Store">Store</option>
    <option value="Street">Street</option>
    <option value="Supermarket / Megastore">Supermarket / Megastore</option>
    <option value="Tattoo Parlor">Tattoo Parlor</option>
    <option value="Technology Complex">Technology Complex</option>
    <option value="Temple / Church">Temple / Church</option>
    <option value="Temple / Religious Complex">Temple / Religious Complex</option>
    <option value="Theatre / Concert Hall">Theatre / Concert Hall</option>
    <option value="Theme Park / Entertainment Complex">Theme Park / Entertainment Complex</option>
    <option value="Timberyard">Timberyard</option>
    <option value="Tolls">Tolls</option>
    <option value="Tomb">Tomb</option>
    <option value="Tower">Tower</option>
    <option value="Tower, Guard">Tower, Guard</option>
    <option value="Tower, Mage">Tower, Mage</option>
    <option value="Tower, Telecomms">Tower, Telecomms</option>
    <option value="Tower, Wall">Tower, Wall</option>
    <option value="Tower, Water">Tower, Water</option>
    <option value="Town Square">Town Square</option>
    <option value="Transportation Hub">Transportation Hub</option>
    <option value="Transportation Station">Transportation Station</option>
    <option value="Tree">Tree</option>
    <option value="Treehouse">Treehouse</option>
    <option value="University / Educational Complex">University / Educational Complex</option>
    <option value="Vehicle, Ship">Vehicle, Ship</option>
    <option value="Vehicle, Spaceship">Vehicle, Spaceship</option>
    <option value="Viewpoint">Viewpoint</option>
    <option value="Vineyard / Orchard">Vineyard / Orchard</option>
    <option value="Wall Section">Wall Section</option>
    <option value="Warehouse, Commercial">Warehouse, Commercial</option>
    <option value="Warehouse, Industrial">Warehouse, Industrial</option>
    <option value="Warehouse, Massive / Storage Complex">Warehouse, Massive / Storage Complex</option>
    <option value="Warehouse, Residential">Warehouse, Residential</option>
    <option value="Well">Well</option>
    <option value="Workshop">Workshop</option>
    <option value="World Wonder">World Wonder</option>
  </select>
Parent Location: ""
Construction Date: ""
Date That It Became A Ruin: ""
Ruler / Owner: []
Owning Organization(s): []
Alternate Name(s): ""
Organizations Contesting Ownership: []
Additional Rulers / Owners: []
Owning Rank: ""
Including Vehicle: ""
Connected Rooms: []
---
# {{Title}}

### Pronunciation

## #Subheading

### Credits
---
# Storyteller Notes
***type public notes here***

||secrets||
---
<hr>
<br>

<!--------------------
TABS START
      To easily change tab names, find and replace each of the below items:
          Tab 1
          Tab 2
          Tab 3
          Tab 4
-------------------->
<div style="position: relative; margin-bottom: 50px;">
<div style="width: 100%; display: flex;">

<!--------------------
FIRST TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); border-right: 0px; text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        General
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      General
  </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px); left: 0; right: 0; margin-left: -1px;">
      <div style="padding: 10px;">
<!--- CONTENT IN FIRST TAB --->

## Purpose/Function
#### What is the intented purpose of the building and which, if different, was its original reason for being. Looking for more inspiration?

## Alterations
#### What sort of alterations have been done to the building during the time of its existance and which purposes do they serve?

## Architecture
#### Which is the style of architecture used in this building? Which is the stone or wood used for the walls of its buildings? How do people traditionally adorn their structures (e.g. white picket fences, whitewashed walls with ocean blue roofs or brightly coloured door). Looking for more inspiration?

## Defenses
#### What sort of defensive structures does this building employ. Heavy walls, arrow slits, automated machineguns, alarms all fall under defenses.

## History
#### A short description of the history of the landmark or building. Don't forget that you can add all the important events at the landsmarks's timeline below.

## Tourism
#### What sort of people visit this location as tourists, what are they eager to see and visit and experience? Where do they stay during their time there.
        
      </div>
    </div>
  </details>
</div>

<!--------------------
SECOND TAB
-------------------->
<div style="width: 10%;">
  <details name="Tabs" open>
    <summary style="position: relative;">
      <span style="display: block; background: var(--color-background-secondary); border: 1px solid var(--color-border-primary); text-align: center; padding-top: 10px; padding-bottom: 10px; user-select: none; transform: translateY(-25px); margin-left: -1px;">
        Room
      </span>
    </summary>
<!--- TAB HIGHLIGHTER --->
    <div style="position: absolute; width: 10%; display: block; background: var(--color-background-tertiary); margin-top: -77px; margin-left: -1px; padding-top: 10px; padding-bottom: 10px; text-align: center; border: 1px solid var(--color-border-primary); user-select: none;">
      Room
    </div>
    <div style="position: relative; width: 1000%; display: block; border: 1px solid var(--color-border-primary); background: var(--color-background-primary); transform: translateY(-25px) translateX(-10%); left: 0; right: 0; margin-left: -1px; ">
      <div style="padding: 10px;">
<!--- CONTENT IN SECOND TAB --->

## Design
#### Which are the dimensions of the room? Is it square or rectangular? What colour and what material is the ceiling/floor/walls made of?

## Entries
#### What are the entries (or possibly, exits only) for the room? Are there any windows? Are they locked, barred, reinforced?

## Sensory & Appearances
#### What do people entering the room see, smell, feel and hear. How much lighting is there available and where is it coming from? Is there the foul stench of death penetrating their nostrils, or perhaps the eerie sound of a music box by the window? Is it icy cold or pleasantly warm?

## Denizens
#### Which people, creatures or monsters call this room their home or can be found here regularly? Think rats, cockroaches, Bob the Bard or Hfthang the friendly Cthuhlu.

## Contents & Furnishings
#### What sort of items can be found in the room? Tools, weapons, furniture, electronic devices on the walls, or unique magical puzzles waiting to be solved!

## Valuables & Treasure
#### What treasures wait to be discovered in this room? Hidden stashes of gold and silver? Works of art hanging off the walls? A statue made of emerald on a pedestal in the middle of the room?

## Hazards & Traps
#### What kind of traps and hazards can be found in the room? How are they activated or deactivated? Is there any intricate mechanism locking people inside? Or maybe the floor is lava!

## Special Properties
#### What sort of special properties is the room imbued with? Air ducts, running water, powered by life support, is it airtight or a magic dampening field? Does it have an invisible floor or ceiling, are the walls radiating light, or does it teleport you to another dimension?

## Environment & Effects
#### Think magical or natural effects. Temperature, humidity, pressure, auras, lack of oxygen, antigravity fields etc.

  
      </div>
    </div>
  </details>
</div>

</div>
</div>
<!--------------------
TABS END
-------------------->

---
# Footnotes
---
# Author Notes
