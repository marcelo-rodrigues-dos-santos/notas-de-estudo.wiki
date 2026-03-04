## Virtualização
- **Benefícios**
   - Aproveitamento de recursos subutilizados
   - Economia de energia, manutenção e espaço físico
   - Redução de custos
   - Isolamento de ambientes (*sandbox*)
   - Escalabilidade e elasticidade
   - Base da *cloud computing*
- **Tipos de Hypervisor** (VMM)
   - Tipo 0: embutido no hardware/firmware
   - Tipo 1: Nativo (*Bare Metal*)
   - Tipo 2: Hospedado
- **Técnicas de Virtualização**
   - Virtualização completa (*Full Virtualization*)
   - Paravirtualização (SO modificado, hypercalls)
   - Virtualização assistida por hardware
- **Virtualização de rede**
   - NFV (*Network Function Virtualization*)
   - SDN (*Sofwtare Defined Networking*)
- **Virtualização de armazenamento**
   - Pool de armazenamento lógico
   - SAN e NAS
- **HCI** (Infraestrutura Hiperconvergente)
   - Nós hiperconvergentes: computação, rede e armazenamento
- **Acesso remoto**
   - VNC (*Virtual Network Computing*)
      - Protocolo RFB (*Remote FrameBuffer*)
         - Porta TCP 5800 (navegador) e TCP 5900 (conexão direta)
      - VNC Server
      - VNC Viewer

### VMWare e Hyper-V

| Aspecto | VMWare Sphere | Hyper-V |
| --- | --- | --- |
| Hypervisor | ESXi | Hyper-V |
| Gerenciamento | vCenter | Hyper-V Manager / System Center |
| Migração ao vivo | vMotion | Live Migration |
| Snapshot | Snapshot | Checkpoint |
| Disco Virtual | VMDK | VHD / VHDX |
| Integração | Multiplataforma | Forte integração com Windows |

- **cmdlets** do Hyper-V
```
New-VM     → cria uma nova VM
Start-VM   → inicia uma VM
Stop-VM    → desliga uma VM
```

## Docker

## Kubernetes