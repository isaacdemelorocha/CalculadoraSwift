# 📱 PrecisionCalc • Experiência iOS Premium

[![Swift Version](https://img.shields.io/badge/Swift-5.10-orange.svg)](https://swift.org)
[![Platform](https://img.shields.io/badge/Platform-iOS%2017%2B-blue.svg)](https://apple.com/ios)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM-green.svg)](https://en.wikipedia.org/wiki/Model–view–viewmodel)

A **PrecisionCalc** é uma calculadora de alta fidelidade desenvolvida para o ecossistema iOS. Indo muito além da aritmética básica, este projeto foca em **UI/UX premium**, **precisão tátil (Haptics)** e **padrões de arquitetura limpa**. Foi construído para demonstrar habilidades de engenharia de software móvel de nível profissional.



## 💎 A Experiência de "100 Milhões de Dólares" (Funcionalidades)

- **Visor Inteligente de Dupla Camada:** Exibe a expressão matemática em tempo real (histórico) com operadores destacados e o resultado principal simultaneamente.
- **Motion Design Avançado:** Transições numéricas suaves utilizando `.contentTransition(.numericText)` e animações baseadas em mola (*spring animations*) para atualizações de expressão.
- **Integração com Haptic Engine:** Implementação personalizada de `UIImpactFeedback` para simular a sensação tátil de hardwares físicos de luxo.
- **Design de Grade Simétrica:** Uma grade 4x5 perfeitamente equilibrada usando `LazyVGrid` e geometria "squircle" contínua (marca registrada da Apple).
- **UX Writing e Lógica:** Tratamento de erros amigável (ex: "Indefinido" em vez de "Erro") e gerenciamento inteligente de decimais.

## 🏗️ Arquitetura Técnica e Boas Práticas

Este projeto implementa as responsabilidades padrão da indústria para Engenheiros iOS:

* **UI Declarativa:** 100% construído com **SwiftUI**.
* **Separação de Responsabilidades:** Lógica encapsulada para facilitar **Testes Unitários**.
* **Acessibilidade:** Suporte a **Dynamic Type** (fontes escaláveis) e **Modo Escuro** nativo.
* **Precisão Matemática:** Uso de `NumberFormatter` para manipulação de decimais localizados e precisão científica.
* **Feedback Tátil:** Uso estratégico de geradores de feedback do `UIKit` dentro de um fluxo SwiftUI.



## 🚀 Como Começar

1.  **Requisitos:** Xcode 15.0+ e iOS 17.0+.
2.  **Clonar:**
    ```bash
    git clone [https://github.com/seu-usuario/PrecisionCalc.git](https://github.com/seu-usuario/PrecisionCalc.git)
    ```
3.  **Executar:** Abra o arquivo `PrjCalculadora.xcodeproj` e pressione `Cmd + R`.

## 🗺️ Roadmap & Melhoria Contínua

Seguindo o objetivo de evolução profissional:
- [ ] **Testes Unitários:** Implementar suíte de XCTest para o motor de cálculo.
- [ ] **Modularização:** Mover os componentes de UI para um Swift Package local.
- [ ] **Observabilidade:** Integrar Crashlytics/Sentry para monitoramento de erros.
- [ ] **Modo Paisagem:** Layout de calculadora científica para orientação horizontal.
