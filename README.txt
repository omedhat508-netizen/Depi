Omar Medhat  -  DEPI Cybersecurity Incident Response Project
SOC-PHISH-001 / INC-001  -  Wazuh phishing detection lab
Packaged December 4, 2026

01_Main_Report
   Wazuh_IR_4Week_Report_v3_5.docx / .pdf        Main 4-week report, 42 pages. Includes the December 4
                                                eradication verification, Defender findings and
                                                recovery verification with Figures 16 to 18.

02_Presentation
   Wazuh_Phishing_Detection_v3_5.pptx / .pdf     19-slide deck for the discussion. Slide 18 covers the
                                                verified recovery with three screenshots.

03_Isolation_and_Eradication
   Wazuh_Isolation_and_Eradication_v2_1.docx / .pdf  12 pages. Isolation rule, correction, eradication steps
                                                with evidence, the recovery result, evidence transfer log.

04_INC-001_Ticket
   INC-001_Incident_Ticket_v4.docx / .pdf        5 pages. The incident ticket, written the way a ticketing system record reads. Updated December 4 with the Defender records, the evidence state and the verified recovery.

05_Network_Traffic_Analysis
   Network_Traffic_Analysis_SOC-PHISH-001.docx / .pdf   4 pages. Network indicators and ready Wireshark filters.
   Note: no packet capture was taken in the lab. The document says so plainly and gives the filters to use next time.

06_Detection_Rules
   Wazuh_Phishing_Rules_Setup.docx / .pdf        The custom rules, Sysmon and the FIM setup.

07_Weekly_Reports
   Wazuh_Week1_EN  to  Wazuh_Week4_EN  .docx / .pdf   The four weekly reports. Each week describes the state at
                                                that week; Week 4 carries the final December 4 status.

08_Infographic
   DEPI_Wazuh_IR_Infographic_v3.png / .pptx / .pdf   One-page visual summary, rebuilt December 4 on
                                                  the final evidence: isolation after the correction,
                                                  Sysmon and rule 100700, VirusTotal rule 87105,
                                                  INC-001, the live detonation on the lab VM, the
                                                  completed chain of custody, and the lab architecture
                                                  and technology stack strips.

09_Recovery_Verification
   Wazuh_Recovery_and_Verification_2026-12-04.docx / .pdf   6 pages. Everything done on December 4: the
                                                eradication checks, the Defender findings, the evidence state
                                                and the verified recovery, with Figures 1 to 3.

Key facts used throughout
   Sample: 2218496_44e65a64...xlsx  (CVE-2017-11882, Equation Editor)
   EQNEDT32.EXE SHA-256: 3C4A6B07F30F7F14E4B8AE4F7EDEBE7AD0FB2B9995DC8B8833126CAC862A2C6C
   XLSX post-move SHA-256 (C:\Quarantine): 44E65A641FB970031C5EFED324676B5018803E0A768608D3E186152102615795
   ZIP post-move SHA-256 (C:\SOC-Sim\Quarantine): 5C34C14865F4A98F6CC623710E445F479175AEAFAFCB55614B139FB61CFF9DE7
   The XLSX string matches the VirusTotal Relations value. That is an observed string match, not a VirusTotal verdict.
   Alert: rule 100700, level 12, December 3, 2026 at 18:34:37.848 Cairo time (16:34 UTC), agent 004 widows10Vm.
   C2: andaluciabeach.net / 70.38.21.234. Attempted, not established. Blocked by rule Block-C2-andaluciabeach.

Still open
   Deletion of the .eml copy and the quarantined artifacts, deferred until after submission and after the custody
   record is signed. The chain of custody itself is completed: one handler, Omar Medhat Abdelaziz Abozeid, with
   typed-name electronic attestation on every row; a wet signature can be added on the printed copy.
   The XLSX original is kept in C:\Quarantine as evidence and cannot be re-hashed because Defender blocks reading it; that is recorded as a lab limitation.
