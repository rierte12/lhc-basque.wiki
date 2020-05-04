# Instalatu

Hizkuntza ez dago zuzenean LiveHelperChaten instalatuta, horregatik eskuz egin behar da

## Klonatu karpeta
/lhc_instalatua_dagoen_kokalekua/translation karpetaren barruan kopiatu behar da

Horretarako bi aukera:

Git-aren bidez: git clone https://github.com/rierte12/lhc-basque
Deskargatu karpeta eta igo

## Aktibatu ezarpenetan
Ireki /lhc_instalatua_dagoen_kokalekua/settings/settings.ini.php fitxategian itsatsi ondorengo kodea

31. ilaran 
```
'available_site_access' =>
                        array (
                            0 => 'eng',
                            1 => 'lit',
                            2 => 'hrv',
                            3 => 'esp',
                            4 => 'por',
                            5 => 'nld',
                            6 => 'ara',
                            7 => 'ger',
                            8 => 'pol',
                            9 => 'rus',
                            10 => 'ita',
                            11 => 'fre',
                            12 => 'chn',
                            13 => 'cse',
                            14 => 'nor',
                            15 => 'tur',
                            16 => 'vnm',
                            17 => 'idn',
                            18 => 'sve',
                            19 => 'per',
                            20 => 'ell',
                            21 => 'dnk',
                            22 => 'rou',
                            23 => 'bgr',
                            24 => 'tha',
                            25 => 'geo',
                            26 => 'fin',
                            27 => 'alb',
                            28 => 'heb',
                            29 => 'cat',
                            30 => 'hun',
                            31 => 'site_admin'
                            32 => 'eus',
                        ),
```
***
619. ilaran txertatu hau:
```
     'eus' => 
      array (
        'locale' => 'eu_ES',
        'content_language' => 'eu',
        'dir_language' => 'ltr',
        'title' => '',
        'description' => '',
        'theme' => 
        array (
          0 => 'customtheme',
          1 => 'defaulttheme',
        ),
        'default_url' => 
        array (
          'module' => 'chat',
          'view' => 'start',
        ),
      ),
```
***
## Aktibatu ezarpen barruan
Hizkuntza ezarpenen barruan eu_ES aukeratzean dena euskaraz egon behar luke. Aldeketarik ez badaude saiatu cachea garbitzen