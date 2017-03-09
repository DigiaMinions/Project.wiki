- Stack päälle
- Ota yhteys puttylla webserveriin
user: ec2-user (HUOM! Vaaditaan certi)

- Vaihda home kansiossa .env fileen DB_HOST kohtaan RDS instanssin endpoint.
- Vaihda ~/release/src/components/GraphComponent.jsx tiedostoon Graphite&Grafana palvelimen julkinen ip. (Graphite&Grafana sisäverkon ip on säädetty vakioksi ja sitä oli tarkoitus käyttää, mutta siihen ei pysty yhdistämään. Sitä voi pingata mutta webserver ei saa siihen yhteyttä. Käytetään ulkoverkon ip:tä.)
- sudo reboot

- Mene webserverin osoitteeseen selaimella. Voila.

Aina kun lisätään laite, käyttäjän on kirjauduttava uudelleen sisään jotta palvelin ryhtyy kuuntelemaan laitteen viestejä.
