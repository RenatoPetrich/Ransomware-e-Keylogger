# 🛡️ Estudos de Cibersegurança — Ransomware e Keylogger

## Sobre o repositório

Este repositório tem como finalidade documentar os estudos sobre malwares realizados na plataforma DIO, com foco em **Ransomware** e **Keylogger**, abordando seus conceitos, características, riscos e estratégias de defesa e prevenção.

O projeto possui caráter educacional e busca contribuir para o desenvolvimento de conhecimentos em segurança da informação, análise de ameaças e proteção de sistemas computacionais.

## Objetivos

- Compreender o funcionamento e os impactos dos principais tipos de malware.
- Identificar possíveis vetores de infecção e indicadores de comprometimento.
- Conhecer mecanismos de detecção, prevenção e mitigação de ameaças.
- Desenvolver uma visão crítica sobre segurança da informação e proteção de dados.
- Incentivar práticas éticas e responsáveis em cibersegurança.

## 1. Ransomware

O ransomware é um tipo de software malicioso que restringe o acesso a sistemas ou dados, frequentemente por meio da criptografia de arquivos, exigindo um resgate para sua suposta recuperação. Algumas variantes também realizam o roubo de informações para fins de extorsão.

### Principais riscos

- Indisponibilidade de arquivos e serviços.
- Perda ou vazamento de informações confidenciais.
- Interrupção das atividades operacionais.
- Prejuízos financeiros e danos à reputação.

### Estratégias de defesa e prevenção

- Adotar a estratégia de backup **3-2-1**: três cópias dos dados, em dois tipos de mídia, com uma cópia fora do ambiente principal, preferencialmente offline ou imutável.
- Testar periodicamente a restauração dos backups.
- Manter sistemas operacionais e aplicações atualizados.
- Utilizar antivírus e soluções de detecção e resposta em endpoints (EDR).
- Restringir privilégios administrativos e segmentar a rede.
- Proteger acessos remotos com autenticação multifator (MFA).
- Filtrar mensagens, links e anexos suspeitos.

## 2. Keylogger

O keylogger é um mecanismo de registro das teclas digitadas pelo usuário. Pode ser implementado por software ou hardware e, quando utilizado de forma maliciosa, permite a captura de senhas, mensagens e outras informações confidenciais sem autorização.

### Principais riscos

- Roubo de credenciais de acesso.
- Comprometimento de contas pessoais e corporativas.
- Fraudes financeiras e violação de privacidade.
- Exposição de informações sensíveis.

### Estratégias de defesa e prevenção

- Utilizar autenticação multifator, preferencialmente resistente a phishing, como passkeys ou chaves de segurança FIDO2.
- Utilizar gerenciadores de senhas confiáveis e evitar a reutilização de credenciais.
- Instalar programas somente de fontes confiáveis.
- Monitorar processos, extensões de navegador e aplicações suspeitas.
- Restringir a instalação de softwares não autorizados.
- Manter a proteção antimalware atualizada.
- Controlar o acesso físico aos equipamentos e verificar periféricos desconhecidos.

A autenticação multifator reduz o risco associado ao roubo de senhas, mas não elimina a possibilidade de comprometimento de sessões ou de outros dados capturados.

## 3. Defesa em profundidade

A proteção contra malwares deve combinar múltiplas camadas de segurança, reduzindo a dependência de um único mecanismo de defesa.

| Camada | Medidas de segurança |
| --- | --- |
| Prevenção | Atualizações, treinamento, filtragem de e-mails e controle de aplicações. |
| Controle de acesso | MFA, princípio do menor privilégio e senhas exclusivas. |
| Proteção de rede | Firewall, segmentação e monitoramento de tráfego. |
| Detecção | Antivírus, EDR, análise de logs e alertas de segurança. |
| Resposta | Isolamento de dispositivos, investigação e contenção de incidentes. |
| Recuperação | Backups protegidos, restauração testada e validação da integridade dos sistemas. |

## 4. Resposta a incidentes

Em caso de suspeita de infecção por malware:

1. Isolar o equipamento comprometido da rede para limitar a propagação.
2. Comunicar imediatamente a equipe responsável pela segurança da informação.
3. Preservar logs e evidências digitais, evitando alterações desnecessárias no equipamento.
4. Identificar a ameaça, sua origem e a extensão do comprometimento.
5. Remover a ameaça ou reconstruir o sistema a partir de fontes confiáveis.
6. Revogar sessões comprometidas e alterar credenciais utilizando um dispositivo seguro.
7. Restaurar os dados a partir de backups íntegros, quando necessário.
8. Documentar o incidente e revisar os controles de segurança.

Em casos de ransomware, o pagamento do resgate não é recomendado, pois não garante a recuperação dos dados nem impede sua divulgação.

## 5. Conscientização e boas práticas

A segurança da informação depende tanto de recursos tecnológicos quanto do comportamento dos usuários. A educação contínua, a identificação de tentativas de engenharia social e a adoção de políticas de segurança são fundamentais para reduzir a superfície de ataque.

Essas medidas contribuem para a preservação dos três pilares da segurança da informação: **confidencialidade, integridade e disponibilidade (CID)**.

## Referências e materiais complementares

- [DIO — Digital Innovation One](https://www.dio.me/)
- [CERT.br — Cartilha de Segurança para Internet](https://cartilha.cert.br/)
- [CISA — StopRansomware](https://www.cisa.gov/stopransomware)
- [MITRE ATT&CK — Data Encrypted for Impact (T1486)](https://attack.mitre.org/techniques/T1486/)
- [MITRE ATT&CK — Keylogging (T1056.001)](https://attack.mitre.org/techniques/T1056/001/)
- [NIST — Cybersecurity Framework](https://www.nist.gov/cyberframework)

## ⚠️ Aviso ético e legal

Este repositório destina-se exclusivamente a fins acadêmicos, educacionais e de pesquisa em segurança da informação. Eventuais experimentos devem ser realizados somente em ambientes controlados, isolados e devidamente autorizados, sem utilização de dados reais de terceiros.

O conhecimento adquirido deve ser aplicado de maneira ética, responsável e em conformidade com a legislação vigente.

## Conclusão

O estudo de ransomware e keylogger permite compreender os riscos associados aos softwares maliciosos e a importância da adoção de medidas preventivas. A combinação de controles tecnológicos, conscientização dos usuários e planejamento de resposta a incidentes é essencial para fortalecer a segurança dos ambientes digitais.
