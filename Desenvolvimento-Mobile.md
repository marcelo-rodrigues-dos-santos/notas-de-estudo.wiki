# Flutter/Dart
- Comandos CLI
```
flutter --version              // Versão do Flutter
flutter create meuProjeto      // Criação do projeto
flutter doctor                 // Diagnóstico de dependências e configurações
flutter pub get                // Instalações de dependências
flutter run                    // Compilação e execução
flutter build apk              // Geração de apk para Android
```
- Arquivos do projeto
   - **/lib** (pasta do arquivo **main.dart**)
   - **pubspec.yaml** (dependências e recursos)
- Padrões de Gerenciamento de Estado
   - Redux
   - Provider
   - GetX
   - Riverpod
- Widgets
   - MaterialApp
   - Scaffold
   - Container
   - Text
   - Image
   - Row/Column
   - GestureDetector
```
Ciclo de vida de um StatefulWidget:

1) createState()
2) initState()
3) buildState()
4) setState()
5) disposeState()

Navegação entre telas:

Navigator.push()
Navigator.pop()
```

<hr>

- Configuração do celular **Android** para teste de Apps
```
Configurações → Sobre o telefone         // Ativar modo desenvolvedor
toque 7x em “Número da versão”
Configurações → Sistema → Desenvolvedor  // Ativar depuração USB
Ativar Depuração USB
adb devices                              // Conectar no PC
flutter run -d android                   // Rodar o App
```
- Ativar **KVM** (*Kernel-based Virtual Machine*)
```
egrep -c '(vmx|svm)' /proc/cpuinfo       // Verificar suporte da CPU
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils // Instalar KVM
sudo adduser $USER kvm                   // Adicionar seu usuário ao grupo KVM
sudo adduser $USER libvirt
ls /dev/kvm                              // Verificar se KVM está ativo
ls -l /dev/kvm                           // Verificar permissões
sudo chmod 666 /dev/kvm                  // Dar a permissão
```