# Script de instalação do Arch Linux
*This documentation is to guide portuguese speakers.*

Esse é um script simples criado em ShellScript feito para facilitar a instalação do Arch Linux e evitar digitar tanto. Inicialmente eu criei esse script para uso pessoal e para fins de estudo, mas você pode usar para qualquer outro motivo. E se você quiser ajudar e contribuir com esse projeto, sinta-se livre pois é gratuito e de código aberto para você fazer o que quiser.

É um script destinado à usuário intermediários/avançados, porque não instala todas as coisas do zero. Isso só vai instalar e configurar os pacotes após montar seu sistema na partição '/mnt' e mudar para o chroot do Arch.

Se você é um novato e não sabe muita coisa sobre o Arch Linux, recomendo ler a [Wiki do ArchLinux](https://wiki.archlinux.org/index.php/Main_page_(Portugu%C3%AAs)).

ATENÇÃO: Eu não testei esse script em uma instalação real ainda. Se você encontrar quaisquer bugs, por favor reporte na aba 'Issues' aqui do GitHub.

### Carregue o mapa do teclado:

```sh
$ loadkeys br-abnt2
```

### Sincronize o relógio:

```sh
$ timedatectl set-ntp true
```

### Mostre a lista de partições:

```sh
$ fdisk -l
```

### Formate as partições e deixe apenas Linux como incializável: 

```sh
$ cfdisk
```

### Formate a partição X para ext4 e a partição Y para swap (e ative ela):

```sh
$ mkfs.ext4 /dev/sdaX
$ mkswap /dev/sdaY
$ swapon /dev/sdaY
```

### Monte a partição X em /mnt:

```sh
$ mount /dev/sdaX /mnt
```

### Edite a lista de espelhos e coloque o servidor mais próximo no topo:
Vá para o servidor mais próximo e use "CTRL + K" para recortar e depois cole no topo usando "CTRL + U". Salve usando "CTRL + O" e feche usando "CTRL + X"

```sh
$ nano /etc/pacman.d/mirrorlist
```

### Use o script do pacstrap para instalar os pacotes essenciais em /mnt:

```sh
$ pacstrap -i /mnt base base-devel
```

### Gere o fstab:

```sh
$ genfstab -U /mnt >> /mnt/etc/fstab
```

### Verifique se o fstab está certo (veja se todas as partições estão ali):

```sh
$ cat /mnt/etc/fstab
```

### Mude para o shell do novo sistema como root:

```sh
$ arch-chroot /mnt
```

### Faça o download e execute o script:

```sh
$ pacman -Syu ; pacman -S git
$ git clone https://github.com/renanmarcs/install-arch.git
$ cd install-arch ; chmod a+x install.sh install-pt.sh
$ ./install.sh
```