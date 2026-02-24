Introdução ao Suricata
======================

.. index:: Suricata

Um motor de Código Aberto para Detecção de Ameaças de Rede
----------------------------------------------------------

O Suricata é um sistema de código aberto para deteção (IDS) e prevenção de
invasões (IPS), bem como de monitoramento de segurança de redes (NSM).
A ferramenta é desenvolvida e mantida por uma vasta comunidade sob a orientação
da *Open Information Security Foundation (OISF)*. O projeto começou em 2009, e
seu primeiro lançamento foi em 2010.

The original goal of the Suricata IDS project was to develop an intrusion detection engine based on signatures, similar to its ancestor Snort but with different technological choices. The aim was to build a network IDS that would share the same detection language as Snort and have a strong focus on community. The early technology choices were to implement multi-threading, advanced HTTP support, and a port-independent protocol recognition.

Over the following dozen years or so, the project—made possible thanks to public funding—has continued to evolve. Overseeing the evolution of the platform is the `OISF <https://oisf.net/>`_, a non-profit organization created to receive the funds and take care of promoting and organizing Suricata’s growth.

Most of the funding for the project now comes through private organizations via consortium membership. The foundation and the consortium members play a significant role in advancing the technology, but Suricata development has always been and remains a community undertaking.

People outside the foundation have made revolutionary proposals, which have profoundly changed the face of the project. They have helped Suricata to evolve over the years in order to stay current, attractive, and focused on threat detection. The timeline below illustrates some of the major Suricata milestones.

.. figure:: img/Suricata_Timeline.png

   Timeline of major Suricata versions.

.. include:: 12years.rst
