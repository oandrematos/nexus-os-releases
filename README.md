# Nexus OS · Distribuições oficiais

Este repositório público é exclusivo do Nexus OS. Aqui ficam as notas de versão, instaladores de desktop, imagens do sistema, pacotes OTA e metadados de verificação publicados pelo projeto.

[Abrir o Nexus OS na Web](https://nexusdesktop2026.dpdns.org/) · [Consultar releases](https://github.com/oandrematos/nexus-os-releases/releases)

## Disponibilidade

A versão Web está disponível. Os instaladores e as imagens do sistema ainda estão em desenvolvimento. Um canal vazio significa que não há atualização disponível.

| Canal | Uso | Índice |
| --- | --- | --- |
| stable | Versões estáveis | [stable.json](channels/stable.json) |
| beta | Testes opcionais | [beta.json](channels/beta.json) |

## Distribuição e verificação

Cada atualização futura terá um manifesto assinado em Ed25519 e arquivos com SHA-256 e tamanho declarado. A chave de confiança será incorporada ao cliente. Os índices apenas indicam candidatos. O cliente deverá validar assinatura, canal, plataforma, arquitetura, sequência e integridade antes de instalar. O sistema instalado usará partições A/B com reversão se o novo sistema não iniciar.

Nunca publique neste repositório código privado, credenciais, cópias de dados, chaves de assinatura ou pacotes de outros projetos.
