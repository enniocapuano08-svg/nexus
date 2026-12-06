# NEXUS — Personal & Business Manager

Progressive Web App (PWA) in italiano, con interfaccia dark premium.

## Contenuto
- Dashboard personale
- Agenda settimanale con impegni ricorrenti modificabili
- Attività con data, ora e priorità
- Progetti: Cappelli, Paestum Heritage, Reselling
- Inventario per progetto
- Registro ricavi e costi
- Obiettivi e abitudini
- Backup ed esportazione/importazione JSON
- Cache offline dopo la prima apertura

## Installazione su iPhone
1. Pubblica tutti i file di questa cartella su un hosting statico con HTTPS (ad esempio GitHub Pages, Netlify o un hosting personale).
2. Apri l'indirizzo pubblicato con Safari su iPhone.
3. Tocca Condividi → Aggiungi alla schermata Home.
4. Avvia NEXUS dall'icona appena creata.

La modalità PWA richiede HTTPS (eccetto localhost). Il service worker abilita la cache offline dopo il primo caricamento.

## Dati e privacy
I dati sono salvati nel localStorage del browser/dispositivo. Non vengono inviati a un server e non si sincronizzano automaticamente tra dispositivi. Usa Impostazioni → Esporta backup JSON per conservarne una copia.

## Nota
Questa è una prima versione operativa. Gli orari iniziali sono modificabili e vanno verificati con gli impegni reali. I promemoria push non sono inclusi in questa versione.
