The following contracts govern the Sayma v2 development. 

- [Software/gateware solicitation W911QX-19-Q-0166](https://www.fbo.gov/index.php?s=opportunity&mode=form&id=9f270a64ff963bf91530947b5449845b&tab=core&_cview=0)

- [Hardware solicitation W911QX-19-Q-0060](https://www.fbo.gov/index?s=opportunity&mode=form&id=6d0280e7265cd24ebbd85e1dc1b06fdc&tab=core&_cview=0)

Excerpts from the contracts are reproduced below for easier reference. 

## Hardware Technical Requirements  

The hardware vendor is responsible for several Deliverables. Deliverable details can be found in the contracts above and and corresponding github Issues. 
- Design review 	
- **HT3** manufacturing, baseline testing	
- **HT4** Documentation and Module Management Control (MMC)	
- **HT5** demonstration system 	
- **HT6** round up 	

### C.3.2.1 Definitions and Specifications

Note that MicroTCA is an open standard for embedded computing specified by the PCI Industrial Computer Manufacturers Group (PICMG) and PCI is an abbreviation for Peripheral Component Interconnect. 

Let **TS-MTCA** be a MicroTCA crate configured as follows:
- 1 NAT NATIVE-R5 (or -R9)
- 1 (or 2) NAT AC 600D
- 1 NAT-MCH Basic Module v3.5

Let **TS1** be a Sayma test setup consisting of the following
- 1 Sayma AMC+RTM
- Powered by advanced technology eXtended (ATX) connector from benchtop supply

Let **TS2** be a Sayma test setup consisting of the following
- Single microTCA chassis configured as TS-MTCA
- 2 Sayma AMC+RTM
- 1 Metlino
- All radio frequency (RF) channels producing 240 MHz sinusoid
- Cards in adjacent slots

Let **TS7** be a Sayma test setup consisting of the following
- Single uTCA chassis configured as TS-MTCA
- 6 Sayma AMC+RTM
- 1 Metlino
- All RF channels producing 240 MHz sinusoid
- Cards in adjacent slots


### C.3.2.2 Digital Dual Mixer Time Difference (DDMTD)

Digital Dual Mixer Time Difference (DDMTD) is the phase detector in the White Rabbit (WR) Phase Lock Loop (PLL) architecture.

### C.3.2.3 Data to Analog Converter (DAC) Startup Synchronization

Deterministic phase alignment between DACs on separate Sayma PCBs between power cycles is an important design criterion and should be considered at all stages of design. 

Test conditions:
- Smart agile waveform generator (SAWG) output on all channels on two (2) Sayma boards, 
240 MHz continuous RF
- Sayma-local transistor-transistor logic (TTL) output at 62.5 MHz
- Use existing ARTIQ real-time input-output (RTIO) infrastructure and TTL PHY
- Laboratory temperature stability +/- 0.5 Celsius (C) 
- Cycle crate power 100 times

Target performance:
- **ST1**: SAWG-SAWG phase alignment error across all power cycles: < 1/f_dac_clk
- **ST2**: SAWG to TTL alignment error across all power cycles: < 0.5 nanosecond (ns)

### C.3.2.4 DAC Synchronization Performance
Phase stability between DACs on separate Sayma PCBs is an important design criterion and should be considered at all stages of the design. This assumes that DAC-FPGA synchronization.

Test conditions:
- SAWG output on all channels on two (2) Sayma boards, 240 MHz continuous RF
- Assume laboratory temperature stability +/- 0.5 C
- Duration: 24 hours

Target performance:
- **ST3**: SAWG-SAWG phase alignment variation less than +/- 0.5 degrees (deg)
- **ST4**: SAWG-TTL alignment variation less than +/-250 picosecond (ps)

### C.3.2.5 DAC Noise 

Low cross talk between adjacent analog channels on same analog front end (AFE) is an important design criterion and should be considered at all stages of the design (particularly layout).

- Cross talk goal: at 240 MHz < -80 dBc.
- Phase noise at 240 MHz (3 dBc margin on AD9154 400 MHz specification reduced by 20*np.log10(240/400) ):
    - 10 Hz offset, < -98 dBc
    - 100 Hz offset, < -107 dBc
    - 1000 Hz offset, < -124 dBc  
    - 10,000 Hz offset, < -130 dBc
- Spurs:
    - < -60 dBc spurious-free dynamic range (SFDR) across operating range at maximum amplitude

------------------
HARDWARE DEVELOPER -- CREOTECH

# C.3.3 DELIVERABLES
Deliverables shall be provided to ARL according to the following schedule.  


|DELIVERABLE	                                | SECTION	|DELIVERY DATE|
|-----------------------------------------------|---------------|-------------|
|Design review 	                                | C.3.3.1	| 10/15/2019  |
|HT3 manufacturing, baseline testing	        | C.3.3.2	| 11/15/2019   |
|HT4 Documentation and Module Management Control (MMC)|C.3.3.3	| 12/15/2019  |
|HT5 demonstration system 	                | C.3.3.4	| 1/15/2021  |
|HT6 round up 	                                | C.3.3.5       | 03/15/2021   |

If software dependencies are not met by the Delivery Date the Contractor may proceed to ship the HT5 demonstration system (C.3.3.5) without successful completion of the dependent tests ST1, ST2, ST3 and ST4.

If bug fixes are substantial (eg replacing multi-pin SMD), PCBs will be returned to Contractor for repairs. Contractor pays for repair and one-way shipping. Limit to ten (10) shipping round trips. The Contractor shall hold in reserve resources sufficient to prepare up to two (2) replacement PCBs of each type in the case of catastrophic damage or shipping loss. 

## C3.3.1 Design Review

Review of schematics for all PCBs to include component part numbers, high-level component interconnection, power budget, high-level layout of all PCBs including location of ICs, board-to-board headers, RF shielding, heat sinks, mechanical support and front panel design. 

Review of detailed schematics for all PCBs, finished component interconnections, signal integrity analysis, thermal analysis, power analysis, final PCB routing. Post design files to github and tag. By conclusion of the review, layouts should be ready for manufacture. 

Delivery is complete when technical point of contact (TPOC) signs off on the drawings.

## C.3.3.2 HT3 manufacturing, baseline testing

Fabricate PCBs in the following quantities. TPOC provides sign off prior to commencement of manufacturing.
- Metlino AMC v1.0: print 10 PCBs, stuff 4
- Sayma AMC v2.0: print 10 PCBs, stuff 6
- Sayma RTM v2.0: print 10 PCBs, stuff 6
- BaseMod v2.0: print 20 PCBs, stuff 12
- TestMod v2.0: print 6 PCBs, stuff 6 

Expectations for testing of all stuffed PCBs:
- Atomic documentation of tests and bug reporting using the github Issue tracking system.
- Thermal test in TS7
    - goal: maximum temperature of measured integrated circuits (IC) < 65 C
    - Monitor temperature of a subset of ICs using Module Management Controller (MMC) Intelligent Platform Management Interface (IPMI).
- crate power-on with all boards and with arbitrary RTM unplugged in TS7
- Hot swap arbitrary AMC and RTM boards in TS7
- Power-on with or without RTM unplugged in TS1
- IC testing using any suitable FPGA intellectual property (IP) (eg Xilinx) for all ICs. Tested individually.
- Design and implement test to simulate heavy loading of a system configured as TS1. 
The test is expected to simultaneously exercise the following subsystems
    - Inter-Integrated Circuit (I2C), serial peripheral interface (SPI), address all ICs from FPGA round robin at full speed, reading chip ID or write then read if it doesn't have an ID register
    - 2 TestMod PCBs installed dissipating representative power
    - AD built-in DAC JESD pseudo-random binary sequence (PRB)S test at ten (10) gigabits per second (Gb/s) lane for both DACs
    - SDRAM PRBS tests at >= 64 Gb/s
        - use tests that are included in MIG, i.a. hammer 0 and 1, PRBS
    - AMC backplane Ethernet PRBS at >= 1 Gb/s
    - Small Form-factor Pluggable (SFP) loop-back PRBS at 6 Gb/s
    - AMC backplane transceivers PRBS at 6 Gb/s
    - FPGA Mezzanine Card (FMC) loop-back
    - Realistic FPGA fabric load and clock activity
- MMC configuration including power supply sequencing and IPMI
- Contractor shall test MMC firmware on TS7 system prior to distribution.

Publish MCH configuration file used for these tests with TS-MTCA and NATIVE-R5.
Ship hardware to ARL or designated partner labs. The Contractor retains the following PCBs for testing and as backups 
in case of system integrator hardware failure: 2 Sayma AMC, 2 Sayma RTM, 4 BaseMod, 1 Metlino. 

If errors arise after shipping of hardware, Contractor shall debug and test on TS2.

Delivery is complete when the TPOC confirms receipt of hardware.

## C.3.3.4 HT4 documentation and MMC
- Develop and document fixes for hardware bugs.
- Each board should have a serial number and a wiki page to document test results and rework. 
- MMC configuration
    - Publish source on github within sinara-hw domain.
    - Explicit instructions for building and flashing.
    - Follow ARTIQ release structure: tag official releases, change log.
- Formal hardware documentation maintained in github
    - Use the software tool Sphinx.
    - Setup automatic rendering on readthedocs.org with webhook to git pushes.
    - Embed link in github.com that links to readthedocs.org.
    - scope: Expected content is superset of existing Sayma v1.0 documentation

HT4 delivery is complete when documentation and source is committed to github and accepted by the TPOC.

## C.3.3.5 HT5 demonstration system 

Build a demonstration system that is fully assembled and tested. Collect code and test results from other Developers for ST1 to ST4. The system shall consist of the following components.

- TS-MTCA
- 1 Metlino serving as ARTIQ Master
- 2 Sayma v2 (AMC + RTM)
- 4 BaseMod v2
- Test jigs, clock hardware, documentation and ARTIQ Python code needed to demonstrate the following:
  - ST1, ST2, ST3 and ST4
- Use SAWG >= 2.0
- Ship demonstration system to ARL.
- ARL will return clock hardware to the Contractor one (1) month after delivery. All other parts will remain property of ARL.

HT5 delivery is complete when ARL confirms receipt of the demonstration system and TPOC successfully runs test code. 
ARL has 1 (one) month to conduct tests.

## C.3.3.6 HT6 Round Up 

Update schematics and layout to remedy bugs.

Publish to github list of factory acceptance tests including expected results and failure criteria.
