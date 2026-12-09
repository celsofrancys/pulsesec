# PulseSec — Central Interativa de Cibersegurança

Hub interativo de **Threat Intelligence**, **análise de logs**, **inspeção de URLs e cabeçalhos de e-mail**, **laboratório de senhas** e **playbooks de resposta a incidentes (SOC / Blue Team)**.

🔗 **Demo ao vivo:** [https://celsofrancys.github.io/pulsesec/](https://celsofrancys.github.io/pulsesec/)

## Funcionalidades

* **Mapa Global 3D:** Visualização interativa com rotação, zoom, filtro por vetor de ataque, foco no Brasil e feed de eventos em tempo real.
* **Analisador de Logs:** Detecção de falhas de autenticação/força bruta, SQL Injection, Path Traversal e varredura de caminhos sensíveis, com geração de comandos `ufw` e exportação `.TXT`.
* **Inspetor de Links & Phishing:** Análise heurística de `HTTP`/`HTTPS`, IPs diretos, Punycode (`xn--`), encurtadores, subdomínios e termos de urgência.
* **Inspetor de Cabeçalhos de E-mail:** Verificação de alinhamento entre `From` e `Return-Path`, IP de origem, saltos `Received` e status de `SPF`, `DKIM` e `DMARC`.
* **Laboratório de Senhas & Higiene:** Cálculo local de entropia em bits, estimativa de força bruta, gerador de senha/passphrase via Web Crypto API e checklist persistente no navegador.
* **Playbooks de Resposta a Incidentes (`INC-101` a `INC-105`):** Cenários de SOC com evidência de log, diagnóstico, comandos copiáveis, checklist interativo salvo no `localStorage` e exportação `.TXT`.

## Tecnologias

* **HTML5 & Canvas API**
* **Tailwind CSS**
* **JavaScript (ES6+)**
* **Web Crypto API**
* **Lucide Icons**

## Autor

Desenvolvido por **Celso Francys** — [LinkedIn](https://www.linkedin.com/in/celsofrancys/) | [GitHub](https://github.com/celsofrancys)
