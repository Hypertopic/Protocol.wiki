Our priority is to finish the migration from Hypertopic v1 to Hypertopic v2 so that every couple of tools can work together through the new protocol.

<table>
<tr><th>Feature</th><th>To do</th></tr>
<tr><td>LaSuli/Argos integration</td><td>Done</td></tr>
<tr><td>LaSuli/Cassandre integration</td><td><a href="https://github.com/Hypertopic/LaSuli/issues/14">Issue #14</a>, Creating a pattern</td></tr>
<tr><td>LaSuli/Steatite integration</td><td><a href="https://github.com/Hypertopic/LaSuli/issues/14">Issue #14</a></td></tr>
<tr><td>Porphyry/* integration</td><td><a href="https://github.com/Hypertopic/LaSuli/issues/16">Issue #16</a></td></tr>
<tr><td>Agorae/Argos integration</td><td>Done</td></tr>
</table>

When the tools migration is over, we will process data to take advantage of the new architecture:
- for data in Argos v2, update IDs of items that refers to Cassandre and Steatite (then remove emulation in Argos),
- for data still in Argos v1, migrate them to Argos v2 (then remove emulation in Steatite). 