# Ferramentas de Implantação na Azure

## Azure Resource Manager

O **ARM (Azure Resource Manager)** fornece uma camada de gerenciamento que permite criar, atualizar e excluir recursos na assinatura do Azure.
Os modelos do **ARM (Azure Resource Manager)** são arquivos JSON (JavaScript Object Notation) que podem ser usados para criar e implantar a infraestrutura do Azure sem a necessidade de escrever comandos de programação.

## Azure Arc

O **Azure Arc** é uma ponte de gerenciamento híbrido e multinuvem que estende os serviços e a governança do Microsoft Azure para ambientes locais, borda (edge) e outras nuvens (AWS, Google). Ele permite gerenciar servidores físicos/virtuais (Windows/Linux), clusters Kubernetes e bancos de dados SQL de forma unificada através do Azure Resource Manager. 

<img src="img/01-azure_arc.png" />

<img src="img/02-azure_arc.png" />

## Azure Bicep

**Azure Bicep** é uma linguagem declarativa de infraestrutura como código (IaC) para o Azure, substituindo JSON (ARM templates) por uma sintaxe concisa, legível e modular. Oferece suporte imediato a novos recursos, módulos reutilizáveis, gerenciamento de estado automático no Azure e validação de código via VS Code






