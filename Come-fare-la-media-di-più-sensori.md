Spesso in casa abbiamo più sensori e l’ideale è avere una media di tutti i sensori che abbiamo in casa.

Per fare ciò, dobbiamo creare un sensore template. 
Basterà aggiungere in configuration.yaml il seguente codice modificandolo con i propri sensori. 

- platform: template<br>
  sensors:
    media_temperature:
      friendly_name: "Media temperature"
      value_template: "{{ ((states('sensor.sensore1')|float + states('sensor.sensore2')|float)/2)|round(1) }}"
      unit_of_measurement: °C

Ovviamente se avete più sensori potete aggiungerli e poi dividere per il numero dei sensori inserirti. 