🚀 PrecisionCalc: The $100M Experience
PrecisionCalc é uma calculadora iOS de alta fidelidade desenvolvida em Swift e SwiftUI, projetada com foco em precisão matemática, estética minimalista e experiência de usuário premium.

🎯 Objetivo do Projeto
Este projeto foi construído para demonstrar o domínio de conceitos avançados de desenvolvimento mobile, indo além da lógica básica e focando em Micro-interações, Arquitetura Limpa e Haptic Feedback.

✨ Funcionalidades Premium
Visor de Duas Camadas: Acompanhamento da expressão matemática em tempo real com destaque para operadores.

Precision Engine: Lógica de cálculo robusta com tratamento de exceções (ex: divisão por zero amigável).

Design Minimalista: Interface simétrica baseada no grid 4x5 com geometria continuous squircle.

Haptic Feedback: Respostas táteis diferenciadas para cliques e operações, simulando hardware real.

Acessibilidade: Escalonamento dinâmico de fontes para resultados extensos e suporte nativo a Dark Mode.

🛠 Tecnologias e Melhores Práticas
Seguindo os requisitos de alto nível do mercado:

Linguagem: Swift 5.10+

Interface: SwiftUI (Paradigma Declarativo)

Arquitetura: MVVM (Model-View-ViewModel) para separação de responsabilidades.

UX/UI: Uso de UIImpactFeedbackGenerator, contentTransition para animações numéricas e Leis de Gestalt para agrupamento de botões.

Performance: Código otimizado para redução de crashes e alta observabilidade.

📦 Como rodar o projeto
Certifique-se de ter o Xcode 15+ instalado.

Clone o repositório:

Bash

git clone https://github.com/seu-usuario/PrjCalculadora.git
Abra o arquivo PrjCalculadora.xcodeproj.

Selecione um simulador (iPhone 15 ou superior) e pressione Cmd + R.

📈 Evolução (Roadmap)
[ ] Implementar Unit Tests para a ViewModel.

[ ] Adicionar Modo Científico em modo Landscape.

[ ] Suporte a Modularização para componentes de UI.

[ ] Integração com Firebase Crashlytics para observabilidade.
