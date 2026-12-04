# Prática: Desafio Opcional 1 • Automação e Systemd

## **Atividade 1: Execução e Auditoria do Script de Backup (Bash)**

### **Análise Crítica**

O script verifica se o arquivo de log existe utilizando uma condição antes de realizar o backup. A variável de data e hora gera nomes únicos para os arquivos, evitando sobrescrever cópias anteriores. O registro das execuções permite acompanhar as manutenções realizadas, identificar erros e facilitar auditorias futuras.

## **Atividade 2: Agendamento Automático com o Cron**

A sintaxe do Cron possui cinco campos que definem o momento da execução de uma tarefa. O primeiro representa os minutos, o segundo as horas, o terceiro o dia do mês, o quarto o mês do ano e o quinto o dia da semana. Esses campos permitem configurar agendamentos automáticos de acordo com a necessidade.

Para executar o script a cada 15 minutos, de segunda a sexta-feira, a expressão utilizada é:

```
*/15 * * * 1-5 $HOME/app-producao/scripts/manutencao-logs.sh
```

## **Atividade 3: Desafio Baseado em Cenário • Unidade de Serviço no Systemd**

O arquivo `/etc/systemd/system/app-producao.service` foi configurado para permitir que a aplicação seja iniciada automaticamente pelo Systemd, utilizando a seguinte estrutura:

```
[Unit]
Description=Servico da Aplicacao App-Producao
After=network.target

[Service]
User=fernando
WorkingDirectory=/home/fernando/app-producao
ExecStart=/usr/bin/python3 -m http.server 8080 --directory backend
Restart=always

[Install]
WantedBy=multi-user.target
```

Os comandos utilizados para configurar, iniciar e verificar o serviço foram:

```
sudo systemctl daemon-reload
sudo systemctl start app-producao
sudo systemctl enable app-producao
sudo systemctl status app-producao
sudo journalctl -u app-producao
```

A diretiva `Restart=always` determina que o Systemd reinicie automaticamente a aplicação sempre que o processo for encerrado, inclusive em situações inesperadas. Isso aumenta a disponibilidade do serviço e reduz a necessidade de intervenção manual após falhas.

## **Atividade 4: Experimentação com Inteligência Artificial**

O Cron é utilizado para executar tarefas periódicas em horários ou intervalos definidos, sendo indicado para jobs em lote (batch), como backups, limpeza de logs e relatórios automáticos. Já o Systemd é responsável por gerenciar serviços contínuos em segundo plano, permitindo inicialização automática, monitoramento e recuperação após falhas. Portanto, tarefas executadas em horários específicos devem utilizar o Cron, enquanto aplicações de backend que precisam permanecer disponíveis continuamente devem ser gerenciadas pelo Systemd.