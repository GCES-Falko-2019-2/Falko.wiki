## Datas
- Início: 03/10
- Final: 15/10

## Objetivos

<p align="justify">Continuar a migração do front-end para o Vuetify e realizar algumas melhorias no back-end.</p>

## Decisões
<p align="justify"> Essa sprint teve um escopo maior em consequência de dívidas técnicas herdadas devido à issues muito extensas, porém, como estava faltando pouco para concluí-las, a equipe optou por pegar novas issues com menor complexidade focadas na continuação da migração dos componentes para o Vuetify, além disso, foi decidido realizar uma issue no backend, já que a sprint passada foi concentrada no front end. </p>

## Planejamento

|                             Issue                             |              Designados              |
| :-----------------------------------------------------------: | :----------------------------------: |
|       [Fix security vulnerabilities due to dependencies](https://github.com/falko-org/Falko/issues/384)        |           Gabriel Ziegler            |
|                [Configure static analysis tool](https://github.com/falko-org/Falko/issues/372)                 |           Gabriel Ziegler            |
|            [Migrar navbar e sidebar para o Vuetify](https://github.com/falko-org/Falko/issues/382)             |           Gabriela Moraes            |
|            [Enviar email de confirmação de cadastro](https://github.com/falko-org/Falko-API/issues/214)            |          Guilherme Siqueira          |
|                 [Migrar dropdowns para Vuetify](https://github.com/falko-org/Falko/issues/386)                 |             Lucas Macedo             |
|               [Migrar date pickers para Vuetify](https://github.com/falko-org/Falko/issues/381)                |            Rossicler Jr.             |
| Ajustar cada bloco para deixar do tamanho da tela na Homepage |             Ramon Sales              |
|                  [Migrar botões para Vuetify](https://github.com/falko-org/Falko/issues/376)                   | Gabriela Moraes e Guilherme Siqueira |
|               [Migrar input fields para Vuetify](https://github.com/falko-org/Falko/issues/378)                |     Rossicler Jr. e Lucas Macedo     |

## Sprint Review

|                                                                          Situação                                                                           |                             Issue                             |              Designados              |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------: | :----------------------------------: |
|                                                                          PR aceito                                                                          |       [PR - Fix security vulnerabilities due to dependencies](https://github.com/falko-org/Falko/pull/385)        |           Gabriel Ziegler            |
|                                                                          PR aceito                                                                          |                [PR - Configure static analysis tool](https://github.com/falko-org/Falko/pull/383)                 |           Gabriel Ziegler            |
|                               PR aberto, porém existe dependência dessa issue com a issue de **Migrar botões para o Vuetify**                               |           [PR -  Migrar navbar e sidebar para o Vuetify](https://github.com/falko-org/Falko/pull/387)             |           Gabriela Moraes            |
| Após problemas tentando utilizar Devise, optou-se por não utilizar nenhuma gem, mas a issue está encaminhada, faltando apenas o envio do token para o email |            [PR - Enviar email de confirmação de cadastro](https://github.com/falko-org/Falko-API/pull/249)            |          Guilherme Siqueira          |
|                                                                             --                                                                              |                 PR - Migrar dropdowns para Vuetify               |             Lucas Macedo             |
|                                                                PR aberto, esperando revisão                                                                 |               [PR - Migrar date pickers para Vuetify](https://github.com/falko-org/Falko/pull/388)                |            Rossicler Jr.             |
|                                                                             --                                                                              | Ajustar cada bloco para deixar do tamanho da tela na Homepage |             Ramon Sales              |
|                                         O PR foi corrigido durante a sprint, porém novas alterações foram exigidas                                          |                  [PR - Migrar botões para Vuetify](https://github.com/falko-org/Falko/pull/379)                   | Gabriela Moraes e Guilherme Siqueira |
|                                                  PR já aceito e mergado no repositório oficial do projeto                                                   |               [PR - Migrar input fields para Vuetify](https://github.com/falko-org/Falko/pull/380)                |     Rossicler Jr. e Lucas Macedo     |
