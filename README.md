<img src="assets/banner.svg" width="100%" alt="NyuPlant™ · Batch plant simulation, from dosing to transfer">

<h1>From a P&amp;ID to a live OPC UA signal</h1>

<p>Can a controller read a plant before anyone builds it? NyuPlant models a 100 L batch reactor and exposes its instruments through an OPC UA server. A 4diac FORTE client has already connected to the simulated plant.</p>

<p><strong>v0.8.0</strong> · Engineering package and simulation complete · Distributed control in progress</p>

<h2>Follow a batch through the plant</h2>

<p>Start at the two tanks on the left. Follow the black lines into the reactor, then trace the outlet at the bottom to the product tank. The animated header illustrates the flow path without modelling batch timing.</p>

<a href="assets/pid-NYU-PID-001.png"><img src="assets/pid-NYU-PID-001.png" width="100%" alt="Full piping and instrumentation diagram with the two dosing lines, reactor jacket loop and product transfer"></a>

<p><sub>NYU-PID-001 · Revision 0.5 · Draft · ISA-5.1 and ISO 10628 · <a href="assets/pid-NYU-PID-001.png">Open the full drawing</a></sub></p>

<details open>
<summary><strong>100 · Dosing</strong> &nbsp; Where do the feed lines meet?</summary>
<p>Trace the outlet of tank <code>T-101</code> through pump <code>P-101</code> to nozzle <code>N1</code>. The second feed from <code>T-102</code> takes a separate path to <code>N2</code>. Both enter the same vessel, <code>R-201</code>.</p>
</details>

<details>
<summary><strong>200 · Reaction</strong> &nbsp; Which temperature does the controller see?</summary>
<p>Find <code>TT-201</code> on the left of the reactor. It measures the contents. On the right, <code>TT-202</code> measures the water in the jacket loop. The drawing shows how the two measurements fit into the planned cascade control scheme for the exothermic reaction.</p>
</details>

<details>
<summary><strong>300 · Transfer</strong> &nbsp; Where does the finished batch go?</summary>
<p>From bottom outlet <code>N6</code>, follow the product line through <code>XV-201</code> and pump <code>P-301</code> to tank <code>T-301</code>. The level transmitter on the receiving tank is <code>LT-301</code>.</p>
</details>

<h2>What the controller can test today</h2>

<p>The OPC UA server exposes one variable for each of the 38 I/O signals, with its engineering units and range. A client can follow the process in real time or advance it in steps to repeat a test. Client certificates establish trust, and the connection uses signing and encryption.</p>

<p>The process model tracks mass and energy through dosing, reaction, jacket circulation and transfer. It uses Arrhenius kinetics and can run deterministically at up to 100 times real time.</p>

<details>
<summary><strong>Inspect the engineering package</strong> · 77 requirements and 44 instruments</summary>
<table>
<tr><th>Deliverable</th><th>Scope</th></tr>
<tr><td>NYU-URS-001 v0.3</td><td>77 user requirements across ten areas, from process operation to maintenance.</td></tr>
<tr><td>Tag register</td><td>9 equipment items, 44 instruments and 16 lines. Each equipment item and instrument links back to its requirements.</td></tr>
<tr><td>Drawing exchange</td><td>P&amp;ID drawn in draw.io and read from AutoCAD DXF. DEXPI 2.0.1 topology validated against the official schema.</td></tr>
<tr><td>NYU-IO-001</td><td>38 analog and digital inputs and outputs, with types and ranges in a printable XLSX workbook.</td></tr>
</table>
</details>

<h2>Next milestone: independent unit control</h2>

<p>The next test is to control dosing, reaction and transfer independently with 4diac FORTE. The server connection is working. Completing all three unit controllers is still ahead.</p>

<details>
<summary><strong>Target architecture and remaining milestones</strong></summary>
<p>Each layer runs as a separate process. Standard interfaces allow a layer to be replaced without redesigning its neighbours.</p>
<a href="assets/architecture.svg"><img src="assets/architecture.svg" width="100%" alt="Target architecture from simulated I/O through distributed control and batch management to MES and ERP, with SCADA and a historian"></a>
<p><sub>The highlighted process model is available today. The upper layers show the intended integration.</sub></p>
<table>
<tr><th>Planned layer</th><th>What would demonstrate it</th></tr>
<tr><td>ISA-88 batch management</td><td>A complete BatchML recipe runs across the units.</td></tr>
<tr><td>FUXA SCADA</td><td>Operators monitor the process and respond to alarms.</td></tr>
<tr><td>PostgreSQL and TimescaleDB</td><td>The historian records a batch and produces its audit trail and report.</td></tr>
<tr><td>OPNsense</td><td>Network zones follow the Purdue model.</td></tr>
<tr><td>Odoo Community and MES</td><td>An ERP order starts a batch. Consumption and genealogy are traceable through the ISA-95 integration.</td></tr>
<tr><td>Controller swap</td><td>Repeat the flow with OpenPLC in place of FORTE.</td></tr>
</table>
</details>

<h2>How it is built</h2>

<p>Every feature starts from a written spec traced to the user requirements. It is built with AI coding agents, with every change reviewed by me.</p>

<hr>
<p><sub>Python 3.12 · Public engineering showcase · Source code is private. All rights reserved. Drawings, images and videos may not be reused.</sub></p>
