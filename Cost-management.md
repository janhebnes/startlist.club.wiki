Azure er den største udgift og der er etableret sponsorat via DSvU. 

Den løbende overvågning af omkostning er effektiviseret ved at arbejde med Application Insights for at optimere applikationens forbrug og med Cloud Flare foran for at afværge bots og traffik som forbruger ressourcer uden at det skaber værdi. 

Der indgået Ressource reservation på standard_p0_v3_windows til App Service fra april 2024 og til 2027 for at sikre så billig en drift på det som vi ved vil være et stabilt behov, i CPU og memory (den mindst i produktionssættet).

På nuværende bliver database ressource stadig ændret via runbooks og skaleret i weekenderne, dette vil løbene blive evaluere sammen med de tiltag vi har på Caching, Web Application Firewall samt Application Insights for at optimere omkostningerne på database siden.

Der var store tiltag i 2023 med funktionalitet med elevlog og udruldning til flere klubber samt øget brug af OGN til at styre automatisering af start og landing, hvor service kørte i baggrunden for at starte og lande fly. Disse samlede tiltag medførte at vi i periode med meget aktivitet på startstederne blev ramt af rigtig hård performance problemer og medførte et behov for meget høj skalering af SQL ressourcerne i sommer perioden for 2023 for at sikre en stabil drift. Ovenstående tiltag er for at sikre vi har visibilitet og kontrol over udgifterne uden at miste det vigtigste, nemlig at starter og elevlogs kan arbejdes med. 