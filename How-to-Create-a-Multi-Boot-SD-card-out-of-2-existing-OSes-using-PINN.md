

## Introduction
These instructions explain how to create a multi-boot SD card for the Raspberry Pi that will enable you to select on boot which OS will be used. The 2 OSes are ones that you have previously installed to 2 separate SD cards and customised to an extent that you don't want to lose those customisations.

## Pre-Requisites
- 2 existing uSD cards containing 2 OSes (e.g. Raspbian and Retropie)
- 1 blank uSD card large enough to hold both OSes as a multi-boot SD card
- 1 USB memory stick (or uSD card with USB card reader)
- a USB uSD card reader
- a PC running a version of desktop Linux (Ubuntu assumed)

## Overall Process
The overall process that I will cover will have the following general outline. Each step will be documented along the way.
- Backup the existing OSes
- Make the backups sutiable for installation by PINN
- Make a PINN bootable uSD card
- Use PINN to install the OS backups to the multi-boot card.