# Política de Privacidade — StackFactory

**Última atualização: 18 de dezembro de 2026**

Esta Política de Privacidade descreve o tratamento de dados pessoais no aplicativo Android StackFactory: Empilhe Blocos (com.diegoluan.stackfactory), incluindo as funcionalidades de conta, publicidade e integração com o ecossistema Lumis Core. O responsável pelo tratamento realizado pelo desenvolvedor do StackFactory pode ser contatado pelo e-mail **dlfs.suporte@gmail.com**.

As funcionalidades descritas podem variar conforme a versão instalada, a disponibilidade dos serviços e as escolhas do jogador. As disposições específicas da versão 1.9.1 descrevem seu comportamento quando essa versão estiver instalada; não significam que ela já esteja disponível na loja.

## 1. Informações tratadas e finalidades

| Categoria | Informações e finalidade |
| --- | --- |
| Conta e perfil | Nome de exibição, e-mail e identificador de usuário (UID), quando aplicáveis, para autenticação, identificação, gerenciamento de conta e recuperação do perfil. |
| Progresso e atividade | Pontuações, partidas, horários, recordes, missões, conquistas, preferências e informações de personalização, para funcionamento do jogo, sincronização e recuperação do progresso. |
| Lumis Core | Identificadores de conta, saldo virtual, registros de operações, itens adquiridos, avatares e cosméticos, conforme as funcionalidades disponíveis, para gerenciamento da conta, inventário e integridade das operações. |
| Dados técnicos | Identificadores de instalação ou dispositivo, versão do aplicativo e do sistema, características técnicas, registros de falhas e diagnóstico, para operação, segurança, análise e melhoria do serviço, conforme o SDK e as configurações aplicáveis. |
| Publicidade | Endereço IP (que pode permitir estimar a localização aproximada), identificadores técnicos, interações e informações de diagnóstico, para exibição e mensuração de anúncios, análise e prevenção de fraudes. As permissões de identificador de publicidade foram removidas na versão 1.9.1; outras versões podem ter comportamento diferente. |
| Faixa etária (1.9.1) | Grupo etário calculado no dispositivo a partir de informação voluntária para adequar publicidade e estatísticas. A data de nascimento exata não é armazenada nem enviada; apenas o grupo etário fica salvo localmente, fora do backup do aplicativo. |
| Compras digitais | Quando a compra ou restauração de produtos estiver disponível, identificadores dos produtos, tokens de compra e identificador de conta ofuscado, para processamento, verificação, restauração e prevenção de fraudes. |
| Indicações e serviços de jogos | Identificadores, códigos de indicação, dados de atribuição de instalação, pontuações e conquistas, conforme os recursos utilizados, para atribuição de indicações, rankings e serviços de jogos. |

O aplicativo não necessita de localização precisa por GPS para sua mecânica de jogo. A estimativa de localização por endereço IP nos serviços de publicidade é distinta de uma solicitação de localização precisa.

## 2. Autenticação e armazenamento

Na versão 1.9.1, o acesso ao jogo requer uma conta autenticada: cadastro e login por e-mail e senha (com recuperação de senha) ou entrada com conta Google. Perfis anônimos de versões anteriores podem vincular uma identidade de conta; não há combinação automática de contas distintas. Versões anteriores podem oferecer acesso de visitante ou offline sem conta.

Dados de uma conta autenticada podem ser armazenados no Firebase Authentication, Cloud Firestore e serviços vinculados ao Lumis Core. O nome e o e-mail podem ser recebidos do provedor de autenticação quando o jogador escolhe entrar com sua conta Google.

Na versão 1.9.1, a autenticação inicial requer conexão. Uma sessão autenticada já existente pode permitir funcionamento local durante indisponibilidade de rede; recursos remotos dependem da conexão. A ausência de conexão não equivale à revogação de consentimento. Pontuações, preferências e outros registros podem permanecer no dispositivo. Limpar os dados do aplicativo ou desinstalá-lo pode remover dados locais, mas não exclui automaticamente os registros existentes nos servidores.

## 3. Telemetria, diagnóstico e preferências de privacidade

Na versão 1.9.0, o módulo próprio de estatísticas e telemetria é desativado por padrão. Quando ativado pelo jogador, pode registrar eventos de sessão, partidas, pontuações, habilidades, recompensas, duração e características técnicas, para análise do funcionamento e evolução do jogo.

A configuração de estatísticas também controla a coleta configurada pelo aplicativo no Firebase Analytics e no Firebase Crashlytics. O jogador pode desativar as estatísticas nas configurações do jogo. Essa ação interrompe os envios do módulo próprio, limpa sua fila local e pode iniciar um pedido de remoção de registros próprios de telemetria no Firestore, quando houver uma conta correspondente. A conclusão depende da conexão e do processamento no serviço. Esse mecanismo não equivale à exclusão de todos os dados de outros serviços.

Na versão 1.9.1, o Analytics e os relatórios de falhas do Crashlytics em produção permanecem desativados até uma escolha explícita do jogador que declarou idade adulta. Na primeira utilização elegível, o aplicativo recomenda ativar estatísticas e permite recusar sem perder acesso ao jogo. Preferências anteriores de recusa são preservadas; a escolha é separada da publicidade. Não são feitas novas cópias de eventos analíticos associadas ao UID no Firestore; o SDK de Analytics trata a fila dos novos eventos. O aplicativo não usa o consentimento de Analytics para armazenamento publicitário, personalização de anúncios ou envio de dados de usuário para publicidade. A desativação interrompe novos eventos opcionais e redefine os dados analíticos locais conforme recursos do SDK; não comprova exclusão de eventos já enviados ao Google. Solicitações de exclusão de registros antigos do Firestore continuam disponíveis.

O tratamento necessário para autenticação, sincronização de progresso, segurança e publicidade é independente do consentimento para a telemetria própria.

## 4. Publicidade e serviços do Google

O StackFactory utiliza o Google AdMob para exibição de anúncios. O SDK pode coletar e compartilhar dados técnicos e de publicidade, incluindo endereço IP, localização aproximada inferida, interações, diagnóstico e identificadores, para publicidade, análise e segurança/prevenção de fraudes.

Na versão 1.9.1, as solicitações comerciais de anúncios são limitadas a quem declarou idade adulta e para quem o UMP autoriza solicitações. O aplicativo configura anúncios não personalizados, conteúdo de classificação geral e desativa o identificador próprio do editor. A configuração não significa ausência de tratamento técnico pelo SDK, e versões anteriores podem se comportar de maneira diferente. O jogo continua disponível sem anúncios comerciais ou coleta analítica opcional para menores de idade e para quem não informou idade.

O aplicativo integra o Google User Messaging Platform (UMP) para apresentar opções de consentimento e privacidade quando aplicáveis. As opções de privacidade de anúncios podem ser acessadas no jogo quando disponibilizadas pelo serviço. Desativar a personalização de anúncios ou redefinir/excluir o identificador publicitário no Android não necessariamente interrompe todo tratamento necessário à entrega, mensuração e segurança dos anúncios.

Informações adicionais:

- [Como o Google usa informações de sites e aplicativos que utilizam seus serviços](https://policies.google.com/technologies/partner-sites?hl=pt-BR)
- [Política de Privacidade do Google](https://policies.google.com/privacy?hl=pt-BR)
- [Privacidade e segurança no Firebase](https://firebase.google.com/support/privacy)
- [Divulgação de dados do SDK de publicidade](https://developers.google.com/admob/android/privacy/play-data-disclosure?hl=pt-br)

## 5. Lumis Core e compras digitais

O Lumis Core possibilita o uso de uma conta integrada entre aplicativos participantes do ecossistema. Quando disponível e utilizado, o identificador de conta pode vincular aplicativos, perfil, avatar e itens de escopo global. O progresso e as economias específicas de cada jogo são tratados separadamente, conforme a funcionalidade.

Quando houver compras digitais pela Google Play, o pagamento é processado pela plataforma. O aplicativo pode receber identificadores de produtos e tokens para verificar a compra e restaurar os itens adquiridos. O fluxo de verificação implementado não requer que o jogador informe dados de cartão bancário ao StackFactory.

## 6. Compartilhamento e transferência de dados

O desenvolvedor não vende dados pessoais. Dados podem ser tratados por serviços de infraestrutura, autenticação, armazenamento, análise, publicidade, integridade e distribuição, incluindo Firebase, Google Play, Google Play Games Services e AdMob, na medida necessária às finalidades descritas nesta política.

Prestadores podem tratar informações em nome do desenvolvedor; serviços de publicidade e plataforma também podem realizar tratamentos de acordo com suas próprias políticas. Dados podem ser divulgados quando necessário para cumprir obrigações legais, atender determinações válidas ou proteger direitos e a segurança dos usuários.

Serviços de infraestrutura podem processar dados fora do Brasil. As transferências internacionais devem observar as exigências aplicáveis de proteção de dados e os mecanismos de transferência previstos na legislação.

## 7. Retenção de dados

Os dados de conta, progresso e inventário são conservados enquanto necessários à prestação do serviço, à recuperação de dados e à manutenção dos recursos vinculados à conta. Registros técnicos e analíticos são conservados pelo período necessário às suas finalidades e de acordo com as configurações e regras dos serviços utilizados.

Após uma solicitação de exclusão validada, os dados associados à conta devem ser excluídos ou anonimizados, ressalvadas informações que precisem ser conservadas para cumprir obrigação legal, prevenir fraudes, resolver disputas ou exercer direitos. A retenção excepcional deve se limitar à finalidade e ao período necessários. Cópias de segurança e registros de prestadores podem estar sujeitos aos respectivos ciclos de retenção e descarte.

Para informações sobre a retenção de uma categoria específica ou sobre o andamento de um pedido, utilize o canal de atendimento abaixo.

## 8. Exclusão de conta e dados

**[Solicitar exclusão da conta e dos dados do StackFactory](https://forms.gle/V2kZ2H2GVbAQAjdr6)**

A solicitação também pode ser realizada dentro do aplicativo, quando autenticado, pelo recurso **Excluir conta** nas opções da conta. O pedido é registrado para processamento; seu envio não significa que a exclusão já foi concluída.

Informe os dados mínimos necessários para identificar a conta. Pode ser necessária a verificação da titularidade para evitar exclusões indevidas. Não envie sua senha, códigos de autenticação ou dados de cartão.

Caso utilize uma conta integrada Lumis Core, informe se deseja excluir a conta compartilhada e seus dados associados ou solicitar apenas a remoção dos dados específicos do StackFactory. O atendimento deve esclarecer o alcance e as consequências de cada pedido; desvincular um jogo não equivale a excluir integralmente uma conta.

Também é possível solicitar acesso, correção ou exclusão de informações pelo e-mail **dlfs.suporte@gmail.com**. O atendimento informará o procedimento, as eventuais limitações legais e o andamento da solicitação. A simples desinstalação do jogo não substitui esse procedimento.

## 9. Segurança

Os serviços Firebase e Google utilizados pelo aplicativo empregam conexões protegidas em trânsito. O aplicativo inclui mecanismos de autenticação e de verificação de integridade para proteger operações vinculadas à conta, conforme a disponibilidade e a configuração dos serviços.

Nenhuma medida de segurança elimina completamente todos os riscos. O jogador deve proteger suas credenciais e comunicar suspeitas de uso indevido pelo canal de contato.

## 10. Privacidade de crianças e adolescentes

A proteção dos dados de crianças e adolescentes deve observar seu melhor interesse, a legislação aplicável e as políticas da Google Play. A classificação indicativa de conteúdo não substitui a avaliação do público ao qual o aplicativo é efetivamente destinado.

O público pretendido do StackFactory é composto por adolescentes e adultos. Na versão 1.9.1, uma informação de idade neutra e voluntária permite limitar recursos opcionais; os dados necessários aos serviços escolhidos pelo jogador continuam sujeitos às regras de privacidade e às obrigações aplicáveis. Quando o aplicativo for destinado a crianças, inclusive como parte de um público misto, o desenvolvedor deverá observar os requisitos adicionais aplicáveis à coleta de dados, publicidade, consentimento e proteção desse público. Pais ou responsáveis podem entrar em contato para solicitar informações, exercer direitos ou solicitar a exclusão de dados de menores, após verificação adequada.

## 11. Direitos dos titulares e bases legais

Nos termos da Lei Geral de Proteção de Dados Pessoais (LGPD), quando aplicável, o titular pode solicitar confirmação do tratamento, acesso, correção, informações sobre compartilhamento, anonimização, bloqueio ou eliminação de dados nas hipóteses legais, portabilidade, revogação do consentimento e revisão de tratamentos automatizados nas hipóteses previstas em lei.

Conforme a finalidade e o contexto, o tratamento pode se fundamentar na execução do serviço solicitado pelo usuário, no consentimento quando exigido, no cumprimento de obrigação legal ou no legítimo interesse devidamente avaliado, respeitados os direitos dos titulares e as exigências específicas para menores de idade. As opções de privacidade podem ser alteradas conforme as configurações disponibilizadas.

Para exercer seus direitos, entre em contato pelo e-mail indicado abaixo. A identificação do solicitante poderá ser verificada de maneira proporcional e segura.

## 12. Alterações e contato

Esta política poderá ser atualizada para refletir mudanças no aplicativo, serviços ou requisitos legais. A data da última atualização será indicada no início do documento.

**Aplicativo:** StackFactory: Empilhe Blocos  
**Responsável pelo atendimento de privacidade:** desenvolvedor do StackFactory  
**E-mail:** dlfs.suporte@gmail.com  
**Solicitação de exclusão:** https://forms.gle/V2kZ2H2GVbAQAjdr6
