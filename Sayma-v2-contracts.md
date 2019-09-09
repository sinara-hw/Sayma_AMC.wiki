The following contracts govern the Sayma v2 development. 

- [Software/gateware solicitation W911QX-19-Q-0166](https://www.fbo.gov/index.php?s=opportunity&mode=form&id=9f270a64ff963bf91530947b5449845b&tab=core&_cview=0)

- [Hardware solicitation W911QX-19-Q-0060](https://www.fbo.gov/index?s=opportunity&mode=form&id=6d0280e7265cd24ebbd85e1dc1b06fdc&tab=core&_cview=0)

# Hardware Technical Requirements  

The hardware vendor is responsible for several Deliverables. Deliverable details can be found in the contracts above and and corresponding github Issues. 
- Design review 	
- **HT3** manufacturing, baseline testing	
- **HT4** Documentation and Module Management Control (MMC)	
- **HT5** demonstration system 	
- **HT6** round up 	

## C.3.2.1 Definitions and Specifications

Note that MicroTCA is an open standard for embedded computing specified by the PCI Industrial Computer Manufacturers Group (PICMG) and PCI is an abbreviation for Peripheral Component Interconnect. 

Let **TS-MTCA** be a MicroTCA crate configured as follows:
- 1 NAT NATIVE-R5 (or -R9)
- 1 (or 2) NAT AC 600D
- 1 NAT-MCH Basic Module v3.5
- Let TS1 be a Sayma test setup consisting of the following
- 1 Sayma AMC+RTM
- Powered by advanced technology eXtended (ATX) connector from benchtop supply

Let **TS2** be a Sayma test setup consisting of the following
- Single microTCA chassis configured as TS-MTCA
- 2 Sayma AMC+RTM
- 1 Metlino
- All radio frequency (RF) channels producing 400 MHz sinusoid
- Cards in adjacent slots

Let **TS7** be a Sayma test setup consisting of the following
- Single uTCA chassis configured as TS-MTCA
- 6 Sayma AMC+RTM
- 1 Metlino
- All RF channels producing 400 MHz sinusoid
- Cards in adjacent slots


## C.3.2.2 Digital Dual Mixer Time Difference (DDMTD)

Digital Dual Mixer Time Difference (DDMTD) is the phase detector in the White Rabbit (WR) Phase Lock Loop (PLL) architecture.

## C.3.2.3 Data to Analog Converter (DAC) Startup Synchronization

Deterministic phase alignment between DACs on separate Sayma PCBs between power cycles is an important design criterion and should be considered at all stages of design. 

Test conditions:
- Smart agile waveform generator (SAWG) output on all channels on two (2) Sayma boards, 400 MHz continuous RF
- Sayma-local transistor-transistor logic (TTL) output at 62.5 MHz
- Use existing ARTIQ real-time input-output (RTIO) infrastructure and TTL PHY
- Laboratory temperature stability +/- 0.5 Celsius (C) 
- Cycle crate power 100 times

Target performance:
- **ST1**: SAWG-SAWG phase alignment error across all power cycles: < 1/f_dac_clk
- **ST2**: SAWG to TTL alignment error across all power cycles: < 0.5 nanosecond (ns)

## C.3.2.4 DAC Synchronization Performance
Phase stability between DACs on separate Sayma PCBs is an important design criterion and should be considered at all stages of the design. This assumes that DAC-FPGA synchronization.

Test conditions:
- SAWG output on all channels on two (2) Sayma boards, 400 MHz continuous RF
- Assume laboratory temperature stability +/- 0.5 C
- Duration: 24 hours

Target performance:
- **ST3**: SAWG-SAWG phase alignment variation less than +/- 0.5 degrees (deg)
- **ST4**: SAWG-TTL alignment variation less than +/-250 picosecond (ps)

## C.3.2.5 DAC Noise 

Low cross talk between adjacent analog channels on same analog front end (AFE) is an important design criterion and should be considered at all stages of the design (particularly layout).

- Cross talk goal: at 400 MHz < -80 dBc.
- Phase noise at 400 MHz (3 dBc margin on AD9154 specification):
    - 10 Hz offset, < -94 dBc
    - 100 Hz offset, < -103 dBc
    - 1000 Hz offset, < -120 dBc  
    - 10,000 Hz offset, < -126 dBc
- Spurs:
    - < -60 dBc spurious-free dynamic range (SFDR) across operating range at maximum amplitude