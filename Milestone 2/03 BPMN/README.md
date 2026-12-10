# BPMN

Editable BPMN 2.0 collaboration diagram: [Auftragsfertigung_BPMN.drawio](./Auftragsfertigung_BPMN.drawio)

## Model structure

The diagram contains two participants:

- **Kunde**: submits the initial request and then provides the requested information and sketches.
- **Auftragsfertigung**: the company process, divided into eight lanes:
  Bestellungseingang, Lager, Einkauf, Produktion, Qualitätskontrolle, Versand, Kundenbetreuung and Rechnungswesen.

The diagram uses BPMN start, intermediate and end events, user and receive tasks, exclusive gateways, parallel gateways, sequence flows and message flows.

## Subprocess placement

The expanded subprocess **Auftrag aufnehmen** is placed at the beginning of the company process in the lane Bestellungseingang. It contains three activities:

1. Kundenwunsch aufnehmen
2. Skizzen entgegennehmen
3. Bestellung ins System eintragen

This is a coherent, clearly bounded part of the process. It covers the complete order intake before the warehouse is informed and checks parts availability.

## Process logic

- The XOR gateway after the parts check selects either the available-parts path or the procurement path. After the missing parts arrive and are stored, both paths continue with parts preparation.
- The XOR gateway after quality control selects either direct continuation when no defects are found or repair by Production. Repaired products proceed to packaging without a second quality inspection, matching the EPK and E/C-Net.
- After shipping, an AND gateway starts customer notification and invoice processing in parallel. The invoice is created and sent by post. A second AND gateway synchronises both branches before the process ends.

The process sequence and responsibilities are aligned with the EPK and E/C-Net from Milestone 2.
