/* This is Proton Gen2 smartca project using TTGO T-Call GSM, 8-ch relays, DHT11, Voltage sense and GPS
 * You must know my relays using LOW trigger to activate relays.. i donno why.. haha
 * made by Zulfhanizam Amir Syahputra, info@zulsyah.com
 * 
 * Last update : 23 May 2021
 */

/*
 * ID for Blynk message (V0 : 001 to 010) //Alarm Remote
 * 001 - Lock using alarm default remote
 * 002 - Unlock using alarm default remote
 * 003 - Remote Start using alarm default remote
 * 004 - Open Trunk using alarm default remote
 * 005 - Make siren using alarm default remote
 * 006 - Turn off/on PKE mode on compatible alarm system
 * 007 - Mute siren using alarm default remote
 * 
 * ID for Blynk message (V1 : 001 to 020) //Car ignition
 * 001 - Turn off key ignition
 * 002 - Switch on ACC
 * 003 - Switch off ACC
 * 004 - Switch on ON
 * 005 - Switch off ON2
 * 006 - Switch on ON
 * 007 - Switch off ON2
 * 008 - Switch on STARTER for two seconds then turn off
 * 009 - Start ACC
 * 010 - Start ON and ON2
 * 011 - Start starter for two seconds then turn off starter but remain ACC/ON/ON2 switch on
 * 012 - Simulate human-like starting car sequence
 * 013 - Turn on immobilizer circuit (default: turned on)
 * 014 - Turn off immobilizer circuit
 * 015 - Turn on fuel pump (default: turn on)
 * 016 - Turn off fuel pump
 * 
 * ID for Blynk message (V2 : 001 to 010) //Car ignition using AUX push start system
 * 001 - Remove current state to LOW
 * 002 - Press brake ON
 * 003 - Press brake OFF
 * 004 - Press push-start button ON
 * 005 - Press push-start button OFF
 * 006 - Simulate human-like starting car sequence (Press brake and push-start button simultaneosly for 200ms)
 * 007 - Press push-start button for 200ms (simulate human touch)
 * 008 - Press brake and push-start button for 3 seconds (For cold engine starting)
 * 009 - On starter for two seconds then turn off
 * 
 * ID for Blynk message (V3 : 001 to 050) //Air conditioning
 * 001 - Turn off air-cond system
 * 002 - Turn on air-cond system (default at 10% fan speed and circulating on, 50% cooling with compressor on and front-facing air)
 * 003 - Turn on compressor
 * 004 - Turn off compressor
 * 005 - Turn on circulating mode
 * 006 - Turn off circulating mode
 * 007 - Set blower at front-facing leg
 * 008 - Set blower at front-facing and leg
 * 009 - Set blower at leg only
 * 010 - Set blower at defroster and leg
 * 011 - Set blower at defroster only
 * 020 - Set blower speed to 0% (will turn off aircond-system)
 * 021 ~ 030 - Set blower speed (021 for 10% ~ 030 for 100%)
 * 040 - Set cooling power to 0%
 * 041 ~ 050 - Set cooling power (041 for 10% ~ 050 for 100%)
 * 
 * ID for Blynk message (V4 : 001 to 030) //Car lighting
 * 001 - Turn off headlight
 * 002 - Switch on Auto Headlight (if applicable)
 * 003 - Switch off Auto Headlight
 * 004 - Switch on DIMMER
 * 005 - Switch off DIMMER
 * 006 - Switch on LOW BEAM
 * 007 - Switch off LOW BEAM
 * 008 - Switch on HIGH BEAM
 * 009 - Switch off HIGH BEAM
 * 010 - Switch on FRONT FOG LIGHT
 * 011 - Switch off FRONT FOG LIGHT
 * 012 - Switch on REAR FOG LIGHT
 * 013 - Switch off REAR FOG LIGHT
 * 014 - Set headlight to DIMMER mode
 * 015 - Set headlight to LOW BEAM mode (DIMMER will be still on)
 * 016 - Set headlight to HIGH BEAM mode (DIMMER will be still on and LOW BEAM will turn off)
 * 017 - Set left signal light to ON
 * 018 - Set left signal light to OFF
 * 019 - Set right signal light to ON
 * 020 - Set right signal light to OFF
 * 021 - Set hazard light to ON
 * 022 - Set hazard light to OFF
 * 023 - Set DRL to ON
 * 024 - Set DRL to OFF
 */