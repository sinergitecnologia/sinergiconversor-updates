<div align="center">

<img src="./logo.png" alt="Logo Sinergi Conversor" width="150" />

# Sinergi Conversor

### Conversão e processamento de arquivos para integração de dados no Windows

[![Versão v1.0.42, Windows 10 e 11, Release estável](./assets/status-v1.0.42.svg)](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/latest)

## ⬇️ [BAIXAR SINERGI CONVERSOR PARA WINDOWS](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/latest)

**Versão estável atual: v1.0.42**

</div>

---

## Sobre o Sinergi Conversor

O **Sinergi Conversor** é uma aplicação para Windows desenvolvida para conversão e processamento de arquivos utilizados em processos de integração de dados.

A distribuição oficial e as atualizações do aplicativo são mantidas pela **Sinergitech Tecnologia** através deste repositório.

## Download

> ### [➡️ Clique aqui para baixar a versão mais recente](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/latest)

Na página da versão, localize **Assets** e baixe:

`Sinergi_Conversor_Setup_v1.0.42.exe`

Depois, execute o arquivo para iniciar a instalação. Antes de atualizar uma instalação existente, recomenda-se fazer backup dos dados e configurações locais.

## Instalação

1. Acesse o botão de download acima.
2. Baixe o instalador `.exe` disponível em **Assets**.
3. Execute o instalador do Sinergi Conversor.
4. Conclua as etapas apresentadas pelo Windows.
5. Abra **Sinergi Conversor** pelo menu Iniciar ou pelo atalho criado durante a instalação.

## Atualização automática

O Sinergi Conversor possui um mecanismo integrado de atualização.

Quando uma versão superior à instalada estiver disponível no canal oficial:

1. o programa informa que existe uma nova versão;
2. o usuário decide se deseja atualizar;
3. o instalador é baixado pelo canal oficial da Sinergitech Tecnologia;
4. o download é validado antes da instalação;
5. o instalador da nova versão é iniciado.

A partir da linha **v1.0.10/v1.0.11**, o atualizador utiliza uma pasta dedicada em `LocalAppData`, arquivos temporários exclusivos e proteção contra conflitos com instaladores anteriores.

## Versão estável

### Sinergi Conversor v1.0.42 — 06/12/2026

Hotfix do atualizador, distribuído com o instalador RC1 homologado, sem recompilação.

- Consulta prioritária ao [manifesto público](./version.json), com contingência pela API GitHub.
- Tratamento de limites HTTP 403 e 429.
- Validação de tamanho e SHA-256 antes de executar o instalador.
- Preservação das regras contábeis da v1.0.41.

A instalação e a consulta manual foram homologadas no Windows. O ciclo completo de atualização para uma versão posterior ainda depende de validação. O instalador não possui assinatura Authenticode. Clientes afetados pelo erro 403 na versão anterior podem precisar instalar esta versão manualmente.

### Download oficial v1.0.42

[**Baixar instalador para Windows — v1.0.42**](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/download/v1.0.42/Sinergi_Conversor_Setup_v1.0.42.exe)

| Informação | Valor |
|---|---|
| Arquivo | `Sinergi_Conversor_Setup_v1.0.42.exe` |
| Tamanho | **93.984.711 bytes** |
| SHA-256 | `a69eca853839f7e1fb3aecfbe767591f6eca359894000e31c72006a0484789e8` |
| Release oficial | [v1.0.42](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/tag/v1.0.42) |

Para conferir a integridade do instalador no Windows PowerShell:

```powershell
(Get-FileHash -LiteralPath ".\Sinergi_Conversor_Setup_v1.0.42.exe" -Algorithm SHA256).Hash
```

O hash retornado deve coincidir com o valor SHA-256 apresentado acima.

### Versões anteriores

As versões [v1.0.40](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/tag/v1.0.40) e [v1.0.38](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/tag/v1.0.38) permanecem disponíveis no histórico de releases para consulta e contingência. A versão [v1.0.41](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/tag/v1.0.41) é a versão imediatamente anterior à v1.0.42.

## Histórico contábil da v1.0.41

### Sinergi Conversor v1.0.41 — 06/12/2026

Versão oficial de produção, baseada no instalador RC9 homologado e distribuída **sem recompilação**.

**Principais melhorias:**

- Processamento de folhas de pagamento unificadas, incluindo informações de folha mensal e rescisão no mesmo relatório;
- Leitura das abas **visíveis** da planilha DE/PARA, desconsiderando abas ocultas e muito ocultas;
- Utilização das classificações contábeis da aba unificada **Resumo de para**, quando essa for a única aba contábil visível;
- Aceitação de rubricas duplicadas cujos campos essenciais de contabilização são equivalentes, mantendo o bloqueio de conflitos reais;
- Melhorias na seleção, comparação e revisão das referências DE/PARA para rubricas;
- Catálogo persistente de rubricas da versão PRO, com classificações aprovadas por CNPJ, tipo e contexto da folha, consulta e auditoria;
- Geração de planilhas XLSX e arquivos TXT MicroWork, condicionada às validações de classificação.

**Homologação realizada com o relatório de novembro/2026:** 14 lojas processadas, 397 de 397 lançamentos classificados, 14 arquivos XLSX por loja e 14 arquivos TXT gerados, sem pendências de classificação. Os testes automatizados do RC9 também foram aprovados. Esses resultados referem-se ao cenário homologado, não a todos os arquivos possíveis.

**Observações:** foi preservado um aviso de conciliação de R$ 0,01 entre rubricas extraídas e PDF de origem em uma loja. A importação efetiva dos TXT no MicroWork ainda depende de confirmação no ambiente do cliente. O instalador não possui assinatura digital Authenticode.

## Requisitos

| Item | Requisito |
|---|---|
| Sistema operacional | Microsoft Windows |
| Internet | Necessária para verificar e baixar atualizações |
| Instalação | Permissões do Windows para instalar aplicativos |
| Atualizações | Realizadas pelo canal oficial Sinergitech Tecnologia |

## Segurança

Baixe o **Sinergi Conversor somente através deste repositório oficial**.

Os instaladores são publicados na área de Releases da organização Sinergitech Tecnologia. As versões publicadas podem incluir informações de integridade, como o hash **SHA-256**, permitindo validar o arquivo distribuído.

## Histórico de versões

### [📋 Consultar todas as Releases](https://github.com/sinergitecnologia/sinergiconversor-updates/releases)

Cada Release mantém o instalador correspondente e as informações daquela versão.

## Suporte

Em caso de dúvidas sobre instalação, atualização ou utilização do aplicativo, entre em contato com o suporte da **Sinergitech Tecnologia** através dos canais oficiais da empresa.

---

<div align="center">

**Sinergi | Software e Serviços de Gestão**  

*Sinergi Conversor — distribuição oficial para Windows*

[Última versão](https://github.com/sinergitecnologia/sinergiconversor-updates/releases/latest) • [Histórico de versões](https://github.com/sinergitecnologia/sinergiconversor-updates/releases)

</div>



