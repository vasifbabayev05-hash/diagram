```mermaid
flowchart TB
    A("Çay hövzələri və yeraltı su yataqları üzrə<br/>idarəetmə planlarının (ÇHİP)<br/>hazırlanması")
    B("Çay hövzələri və yeraltı su yataqlarının<br/>CİS-də konturlarının<br/>müəyyənləşdirilməsi")

    A --> B

    B --> L0
    B --> R0
    B --> M0

    subgraph LEFT[" "]
        direction TB
        L0("Yerüstü və yeraltı su hövzələrinin<br/>müəyyənləşdirilməsinin əsas xüsusiyyətləri,<br/>yerli və beynəlxalq elmi-metodiki<br/>yanaşmaların təhlili")

        subgraph LROW1[" "]
            direction LR
            L1("Yerüstü və yeraltı su hövzələrinin<br/>müəyyənləşdirilməsi anlayışı<br/>və əsas prinsipləri")
            L2("Yerli və beynəlxalq təcrübənin<br/>araşdırılması")
        end

        subgraph LROW2[" "]
            direction LR
            L3("Cari metodikanın qiymətləndirilməsi,<br/>üstünlükləri və çatışmazlıqları")
            L4("Çay hövzəsi anlayışı və hövzə əsaslı<br/>idarəetmənin üstünlükləri")
        end

        L0 --> LROW1
        L0 --> LROW2
    end

    subgraph RIGHT[" "]
        direction TB
        R0("Çay hövzələri və yeraltı su yataqları üzrə<br/>geoməkan məlumatlarının əldə edilməsi,<br/>emalı və CİS mühitinə inteqrasiyası")

        subgraph RROW1[" "]
            direction LR
            R1("Geoməkan məlumatlarının<br/>növləri və mənbələri")
            R2("Açıq mənbələrdən geoməkan<br/>məlumatlarının əldə olunması və emalı")
        end

        subgraph RROW2[" "]
            direction LR
            R3("Məlumatların CİS mühitinə<br/>sistemli inteqrasiyası")
        end

        R0 --> RROW1
        R0 --> RROW2
    end

    subgraph MID[" "]
        direction TB
        M0("Respublika ərazisində çay hövzələri və<br/>yeraltı su yataqlarının sərhəd və konturlarının<br/>CİS mühitində müəyyənləşdirilməsi")

        subgraph MROW1[" "]
            direction LR
            M1("CİS mühitində hidroloji və hidrogeoloji<br/>hövzələrin müəyyən edilməsi")
            M2("Respublika ərazisində hidroloji və<br/>hidrogeoloji rayonlaşmanın aparılması")
        end

        subgraph MROW2[" "]
            direction LR
            M3("Yeni metodikanın qiymətləndirilməsi,<br/>üstünlükləri və çatışmazlıqları")
            M4("Yerüstü su hövzələrinin hidroloji<br/>rayonlaşdırılmasında üstünlük verilən metod")
        end

        M0 --> MROW1
        M0 --> MROW2
    end

    M0 --> F("Klassik hidroloji metod")

    subgraph METHOD[" "]
        direction TB
        subgraph FROW1[" "]
            direction LR
            F1("Suayırıcı xətlərin<br/>müəyyənləşdirilməsi")
            F2("İzohipslərin təhlili")
        end

        subgraph FROW2[" "]
            direction LR
            F3("Drenaj şəbəkəsinin<br/>müəyyən edilməsi")
            F4("Axım istiqamətlərinin təhlili")
        end
    end

    F --> FROW1
    F --> FROW2

    FROW1 --> G("ÇHİP üçün elmi əsaslandırılmış sərhəd,<br/>kontur, rayonlaşma xəritələri<br/>və baza məlumatları")
    FROW2 --> G

    classDef top fill:#1d4e89,stroke:#163b66,color:#ffffff,stroke-width:2px;
    classDef major fill:#d9ecff,stroke:#5b8db8,color:#102a43,stroke-width:2px;
    classDef sub fill:#f8fbff,stroke:#8aa9c2,color:#1f2933,stroke-width:1.4px;
    classDef center fill:#eaf4ff,stroke:#6f92b0,color:#102a43,stroke-width:2px;
    classDef method fill:#ffe7a3,stroke:#d4a72c,color:#4a3a00,stroke-width:2px;
    classDef result fill:#d9f2df,stroke:#4c956c,color:#16351f,stroke-width:2px;

    class A,B top;
    class L0,R0,M0 major;
    class L1,L2,L3,L4,R1,R2,R3,M1,M2,M3,M4 sub;
    class MID center;
    class F,F1,F2,F3,F4 method;
    class G result;

```
