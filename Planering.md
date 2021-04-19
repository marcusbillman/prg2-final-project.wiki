# Planering

### Projektbeskrivning

Jag ska skapa ett fjärrstyrningsprogram i Java. Det kommer att bestå av två underprogram: en server för fjärrstyraren och en klient för den fjärrstyrda. All klient-server-kommunikation sker genom att skicka Java-objekt över det lokala nätverket. Klienten ansluter till servern med IP-adress och port, och väntar sedan i bakgrunden på att servern ska svara. När servern upprättat anslutningen till klienten på samma sätt, öppnas ett grafiskt gränssnitt som fjärrstyraren använder. Programmet på klientsidan håller sig dolt utan användargränssnitt. Programmet kommer att byggas objektorienterat med MVC-struktur.

Fjärrstyraren ska kunna (ordnat efter svårighetsgrad)
* öppna dialogrutor (med eller utan inmatningsfält)
* starta program
* köra terminal-kommandon och se utmatningen
* läsa filer
* se datorskärmen (inledningsvis via skärmdumpar men önskningsvis med videoflöde)

Jag inser att mitt program framstår suspekt likt ett slags malware som kallas [Remote Access Trojan (RAT)](https://en.wikipedia.org/wiki/Remote_desktop_software#Malicious_variants). Jag tänker inte kommentera den punkten.