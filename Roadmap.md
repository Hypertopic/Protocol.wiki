Our priority is to finish the migration from Hypertopic v1 to Hypertopic v2 so that every couple of tools can work together through the new protocol.

<table>
<tr><th>Feature</th><th>Progress</th></tr>
<tr><td>LaSuli/Argos integration</td><td>* * *</td></tr>
<tr><td>LaSuli/Cassandre integration</td><td>*</td></tr>
<tr><td>LaSuli/Steatite integration</td><td>* *</td></tr>
<tr><td>Porphyry/Argos integration</td><td>* * + emulation</td></tr>
<tr><td>Porphyry/Cassandre integration</td><td>* *</td></tr>
<tr><td>Porphyry/Steatite integration</td><td>* *</td></tr>
<tr><td>Agorae/Argos integration</td><td>* * *</td></tr>
</table>

Progress status can be `*` on design, `* *` on development, `* * *`on production.


When the tools migration is over, we will process data to take advantage of the new architecture:
- for data in Argos v2, update IDs of items that refers to Cassandre and Steatite (then remove emulation in Argos),
- for data still in Argos v1, migrate them to Argos v2 (then remove emulation in Steatite). 
