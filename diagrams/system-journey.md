title: "Tampere Hacklab — Textile-First Hacklab Passport Journey",
text: `<p>This non-intimidating journey traces an open, self-directed path through Tampere Hacklab for people who already have some familiarity with sewing or textiles, especially those who have often been pushed to the margins of heavier workshop spaces. Rather than enforcing rigid rules or showroom aisles, it frames a suggested route across rooms and machines while treating social friction, burnout pacing, and small wins as legitimate parts of the experience.</p>
        <p>Stage 1 opens in the textile room with domestic sewing machines as a welcoming baseline—highlighting the practical need for accessible domestic machines alongside industrial ones—while pairing early comfort with low-pressure social milestones and quick apparel routes through the vinyl cutter and t-shirt heat press.</p>
        <p>Stage 2 moves across into the woodworking room via the scroll saw, treating power access and spatial orientation as an early quest before branching into the band saw, drill press, and 3D printers. Stage 3 follows the digital and social thread into laser preparation with LightBurn, finding someone to walk you through the laser cutter, and laughing along with real social moments like surviving a long info-dump or taking a breather in the lounge.</p>
        <p>Stage 4 maps the high-respect, coordination-heavy, and intimidating territory—such as scheduling the embroidery machine, arranging welding or plasma sessions, watching plenty of videos before approaching the big table saw, and finding someone who genuinely knows what they are doing around lathes—so newcomers can wander, colour in their passport with pens from the lounge, and set their own pace[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).</p>`,
code: `flowchart TD
    %%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EEEDFE', 'primaryBorderColor': '#534AB7', 'primaryTextColor': '#26215C', 'lineColor': '#888780', 'secondaryColor': '#E1F5EE', 'fontSize': '13px'}}}%%

    subgraph Stage_1 [1. Textile Baseline, Apparel Bridge & Gentle Social Wins]
        DOM_SEW["Domestic Sewing Machine (Tekstiili) — Welcoming Starting Point"] ---> SCROLL["Scroll Saw (Puu) — Rigid Material Bridge"]
        DOM_SEW --> VINYL["Vinyl Cutter — 2D Graphics & Decals"]
        VINYL --> HEATPRESS["T-Shirt Heat Press — Press onto Tees & Fabric"]
        HEATPRESS -. "Combine with Textiles" .-> DOM_SEW
        DOM_SEW -. "Low-Pressure Win: Sit by Lounge & Grab Tea/Pens" .-> SOC_HELLO["Spoke to a Hacklabber — Wasn't So Bad"]
    end

    subgraph Stage_2 [2. Woodshop Quests, Core Tools & 3D Curiosity]
        SCROLL -. "Spatial Quest: Find the Elusive Scroll Saw Plug" .-> SCROLL
        SCROLL --> BAND["Band Saw (Puu) — Bigger Cuts & Confidence"]
        SCROLL --> DRILL["Drill Press / Pole Drill (Puu) — Controlled Holes"]
        SCROLL --> PRINT3D["3D Printers — Slicing, Bed Leveling & Curiosity"]
        PRINT3D --> ELEC["Electronics Benches — Circuits & Tinkering"]
        PRINT3D --> CNC_MILL["Small & Large CNC Milling — Toolpaths & CAM"]
    end

    subgraph Stage_3 [3. Laser Prep, Social Friction & Burnout Recovery]
        SCROLL --> LASER_PREP["Laser Prep: Watch LightBurn Videos"]
        LASER_PREP --> LASER_FIND["Social Milestone: Find Someone to Show You the Laser"]
        LASER_FIND --> LASER["CNC Laser Cutter (Laser)"]
        LASER_FIND -. "Laugh-at-Yourself Win: Survived a 45-Min Info-Dump" .-> INFODUMP["Still Valid Progress"]
        INFODUMP -. "No Pressure, Colour In Your Passport" .-> LOUNGE["Lounge — Pens, Tea & Rest"]
    end

    subgraph Stage_4 [4. High-Respect, Scheduling & Terrifying Territory]
        DOM_SEW --> IND_SEW["Industrial Sewing Machine — Tricky Bobbins & Speed"]
        DOM_SEW -. "Requires Contacting & Booking a Time" .-> EMB["Embroidery Machine (Tekstiili)"]
        BAND --> TABLESAW["Big Table Saw — Terrifying! Watch Lots of Videos First"]
        BAND --> LATHE["Wood & Metal Lathes — Watch Videos + Find Someone Who Really Knows"]
        BAND --> METALLI_MISC["Grinders, Sandblasting & Ultrasonic Cleaner (Metalli)"]
        BAND --> WELD_PLASMA["Welding & CNC Plasma — Arrange Time & Mentor"]
    end

    classDef trigger fill:#FAEEDA,stroke:#854F0B,color:#412402
    classDef process fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef endpoint fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A

    class DOM_SEW,LASER_FIND,LOUNGE trigger
    class SCROLL,VINYL,HEATPRESS,SOC_HELLO,BAND,DRILL,PRINT3D,ELEC,CNC_MILL,LASER_PREP,LASER,INFODUMP,IND_SEW,EMB,TABLESAW,LATHE,METALLI_MISC,WELD_PLASMA process`
    
