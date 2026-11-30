%% ================================
%% CAPA 1: INTERFÍCIE DE TERMINAL
%% ================================
subgraph C1["1. INTERFÍCIE DE TERMINAL (UI)"]
direction TB

        UI1["Colors i Badges<br/>Codis ANSI"]
        UI2["Missatges<br/>titol · ok · error · avis · pregunta"]
        UI3["Taules i Targetes<br/>mostrarTargetes · mostrarTaula<br/>imprimirTiquet"]

        UI1 ~~~ UI2
        UI2 ~~~ UI3
    end

    %% ================================
    %% CAPA 2: NAVEGACIÓ I NEGOCI
    %% ================================
    subgraph C2["2. NAVEGACIÓ I MÒDULS DE NEGOCI"]
        direction TB

        MAIN["main<br/>mostrarCapcaleraPrincipal<br/>mostrarResumGeneral<br/>mostrarMenuPrincipal"]

        MC["Mòdul Clients<br/>menuClients · llistar · gestionar<br/>modificar · eliminar · donarAlta"]

        MP["Mòdul Productes<br/>menuProductes · llistar · gestionar<br/>modificar · reposarEstoc<br/>eliminar · donarAlta"]

        MV["Mòdul Vendes<br/>menuVendes · mostrarEstadistiques<br/>llistar · cercar · registrarVenda"]

        MAIN --> MC
        MAIN --> MP
        MAIN --> MV
    end

    %% ================================
    %% CAPA 3: ESTRUCTURES DE DADES
    %% ================================
    subgraph C3["3. ESTRUCTURES DE DADES EN MEMÒRIA (Vectors Paral·lels, màxim 50)"]
        direction TB

        DC["Vectors Clients<br/>clientIds · clientNoms · clientEmails<br/>clientTelefons · clientActius<br/>clientCount"]

        DP["Vectors Productes<br/>producteIds · producteNoms<br/>producteCategories · productePreus<br/>producteEstoc · producteCount"]

        DV["Vectors Vendes<br/>vendaIds · vendaClientIds<br/>vendaProducteIds · vendaQuantitats<br/>vendaTotals · vendaDates<br/>vendaCount"]

        CERCA["Cerca i Alta<br/>cercarIndexClientPerId<br/>cercarIndexProductePerId<br/>afegirClient · afegirProducte<br/>afegirVenda"]
    end

    %% ================================
    %% CAPA 4: PERSISTÈNCIA
    %% ================================
    subgraph C4["4. PERSISTÈNCIA I DADES BASE"]
        direction TB

        P["inicialitzarDadesBase<br/>guardarDadesFitxer<br/>carregarDadesFitxer"]

        FITXER[("dades_botiga.txt")]

        P <--> FITXER
    end

    %% ================================
    %% RELACIONS ENTRE CAPES
    %% ================================

    C2 --> C1
    C2 --> C3
    C3 --> C4

    %% Relacions internes de dades
    DC --- CERCA
    DP --- CERCA
    DV --- CERCA

    %% ================================
    %% ESTILS
    %% ================================

    style C1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style C2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style C3 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style C4 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px

    style UI1 fill:#bbdefb,stroke:#1565c0
    style UI2 fill:#bbdefb,stroke:#1565c0
    style UI3 fill:#bbdefb,stroke:#1565c0

    style MAIN fill:#c8e6c9,stroke:#2e7d32
    style MC fill:#c8e6c9,stroke:#2e7d32
    style MP fill:#c8e6c9,stroke:#2e7d32
    style MV fill:#c8e6c9,stroke:#2e7d32

    style DC fill:#ffe0b2,stroke:#ef6c00
    style DP fill:#ffe0b2,stroke:#ef6c00
    style DV fill:#ffe0b2,stroke:#ef6c00
    style CERCA fill:#ffe0b2,stroke:#ef6c00

    style P fill:#e1bee7,stroke:#7b1fa2
    style FITXER fill:#e1bee7,stroke:#7b1fa2
CLIENT ||--o{ VENDA : realitza
PRODUCTE ||--o{ VENDA : inclou

    CLIENT {
        int clientIds PK
        string clientNoms
        string clientEmails
        string clientTelefons
        boolean clientActius
    }

    VENDA {
        int vendaIds PK
        int vendaClientIds FK
        int vendaProducteIds FK
        int vendaQuantitats
        double vendaTotals
        string vendaDates
    }

    PRODUCTE {
        int producteIds PK
        string producteNoms
        string producteCategories
        double productePreus
        int producteEstoc
    }