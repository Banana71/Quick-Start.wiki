Welcome to the MiniDexed wiki!

Select a page from the right-hand side of this page.

![minidexed](https://user-images.githubusercontent.com/2480569/161813414-bb156a1c-efec-44c0-802a-8926412a08e0.jpg)

<!--
![green-minidexed-small](https://user-images.githubusercontent.com/2480569/169109422-3bea5b13-3a31-4f22-9c05-42ade11cafea.jpg)
-->

# MiniDexed - Quick Start Guide

A brief introduction to using the miniDexed

__NOTE:__ This Quick Start Guide assumes a Raspberry Pi 2, Zero 2 or later, with Rotary Encoder and Display. Other hardware configurations are possible.

## What is miniDexed?

The **miniDexed** is a DIY synthesizer that emulates eight DX7s, an 8-channel mixer, reverb, and a compressor as acting a limiter — all running on a Raspberry Pi (version 2 or higher).

The DX7 simulation is based on the excellent open-source software Dexed.

# TG – Tone Generator
In miniDexed, each Dexed instance is referred to as a Tone Generator (TG) — labeled TG1 to TG8. For each TG, you can adjust the sound (DX7 patch), volume, panning, reverb send, detune, cutoff, resonance, pitch bend, portamento, poly/mono mode, modulation, and the MIDI channel.
# Voice
A Voice refers to a single DX7 patch. Voices are stored in SysEx banks, which can be copied to the SD card. Each bank contains 32 voices.
Example: The four DX7II Factory banks





Refer to the miniDexed Wiki for required file name formats.
Performance
A Performance stores the complete configuration of all 8 Tone Generators, plus the reverb settings.
Performances are organized into banks, each capable of holding up to 128 Performances.
They are saved on the SD card.
Example: The performances banks included with the miniDexed





Performances from the Laboratory bank



Power up your MiniDexed and set your MIDI keyboard to **MIDI Channel 1**.


This miniDexed - Quick Start Guide was written by [__Banana71__](https://github.com/Banana71).
