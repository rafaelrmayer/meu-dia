# Meu Dia — Etapa zero

Documento de requisitos preliminares, não certificação jurídica ou técnica.

## Propósito
Diário visual de comunicação: registrar experiências com fotos, frases e voz; permitir que a pessoa escolha o que contar e manifeste suas preferências. Não é ferramenta de vigilância, diagnóstico ou avaliação clínica. Projeto independente, gratuito e sem publicidade.

## Inventário preliminar do protótipo HTML
- Foto redimensionada em canvas e convertida em JPEG; frase opcional; áudio gravado; data, horário, visibilidade e reação.
- IndexedDB local, sem chamadas externas explícitas no código. A síntese de voz do navegador pode usar serviços remotos.
- Registros anteriores permanecem armazenados, embora a interface mostre apenas o dia atual.
- Sem controle administrativo, política de retenção ou exclusão integral.

## Requisitos antes de testes com dados reais
- Sem cadastro, telemetria, publicidade, sincronização ou treinamento de modelos com dados pessoais.
- Voz gravada opcional; síntese somente com voz local explicitamente identificada; sem fallback remoto.
- Acesso administrativo separado para registrar, editar, ocultar e apagar; avaliar proteção criptográfica local. PIN de interface não equivale a criptografia.
- Definir retenção proporcional com responsáveis, acesso aos registros anteriores e exclusão integral confirmada. Não implementar exportação ou compartilhamento nesta etapa.
- Solicitar câmera/microfone apenas mediante ação explícita. Limitar duração da gravação, liberar microfone ao sair, evitar gravações concorrentes e reinserção de registros apagados.
- Reencodificar imagens e testar remoção de metadados; tratar falhas de armazenamento, virada do dia e dispositivos compartilhados.
- Informar finalidade, tratamento local, riscos, direitos, responsável e canal privado de contato. Avaliar LGPD, melhor interesse da criança, bases legais, ECA Digital e eventual hospedagem antes de publicar. Não presumir dispensa de obrigações.
- Nunca incluir fotos, nomes ou áudios reais no GitHub, testes ou logs.

## Acessibilidade desde a concepção
- Preservar as duas ações centrais: Contar e Registrar.
- Botões grandes, contraste, foco visível, navegação por teclado e leitores de tela; rótulos explícitos e estados acessíveis.
- Reprodução de voz somente mediante escolha; sem estímulos automáticos.
- Reações opcionais, reversíveis e sem inferência automática de emoções.
- Testar foco na visualização ampliada e retorno, TalkBack, zoom e telas pequenas.

## Critérios de passagem
Revisão dos requisitos pelo autor; implementação com dados fictícios; testes de armazenamento, exclusão, permissões, ausência de tráfego externo e acessibilidade; revisão jurídica antes de uso real ou distribuição pública. Não há validação clínica ou pedagógica declarada.
