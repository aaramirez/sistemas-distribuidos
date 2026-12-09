# Sistemas distribuidos

Muchas máquinas que se comportan como una sola: fallas, relojes de Lamport y vectoriales, replicación, consistencia, CAP, consenso con Paxos y Raft, transacciones distribuidas y CRDT, con un almacén clave-valor replicado que se ve funcionar.

**Ver en línea:** https://aaramirez.github.io/sistemas-distribuidos/

Este repositorio solo tiene el sitio generado. Curso completo: 14 capítulos con laboratorios interactivos, diagramas y prácticas. Los laboratorios son clústeres simulados en la página (cortas la red, apagas nodos, retrasas mensajes) y las prácticas levantan un clúster etcd de verdad en tu computador, sin Docker.

| # | Capítulo |
|---|---|
| 01 | Qué es un sistema distribuido y por qué cuesta tanto |
| 02 | Modelos de sistema: tiempo, fallas e imposibilidades |
| 03 | Tiempo y relojes: físicos, de Lamport y vectoriales |
| 04 | Difusión, orden de mensajes y estado global |
| 05 | Replicación: líder, varios líderes o ninguno |
| 06 | Particionado: repartir los datos entre muchas máquinas |
| 07 | Modelos de consistencia, CAP y PACELC |
| 08 | El consenso y Paxos |
| 09 | Raft: consenso que se puede entender |
| 10 | Tolerancia a fallas bizantinas: cuando un nodo miente |
| 11 | Transacciones distribuidas: confirmar en varias particiones |
| 12 | CRDT: datos que convergen sin coordinarse |
| 13 | Sistemas reales: almacenamiento, coordinación y procesamiento |
| 14 | Prompts para generar código distribuido de producción |
