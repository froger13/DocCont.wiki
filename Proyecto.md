incluir el diagrama de flujo en la entrega uno, además de describir cada una de las clases incluidas, su propósito y descripción de sus métodos y variables. 
# Diagramas de Flujo:
### Login
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/127232435_3298782796910351_1475953033918227967_n.jpg?_nc_cat=106&ccb=2&_nc_sid=730e14&_nc_eui2=AeEGiCzSBYdDVxDAlrmPXYFsCkqrkiHqGDQKSquSIeoYNGwBuescPkI-vUQ7rihZ63-8zbUZe1vciazVzPAFTKj7&_nc_ohc=VmeXwjP-Z7kAX9Onk9z&_nc_ht=scontent.fntr8-1.fna&oh=2a000f2a5ad6011b3afd7492db699562&oe=5FEADC5B)
### Dar alta a doctores
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/128286164_3298782740243690_1096191517254554810_n.jpg?_nc_cat=109&ccb=2&_nc_sid=730e14&_nc_eui2=AeEnIrKKCYqc4d5x2LMYisNwo6_6rDSXYIujr_qsNJdgi0_mYyoVdBGuZ-3vHEOUVdZeQiskVzsZjsjJTrU0VttE&_nc_ohc=8YaUs1FxJU4AX9-nNTr&_nc_ht=scontent.fntr8-1.fna&oh=98ff413426a281e39b06e59cbea99a1a&oe=5FEAC6E5)
### Dar alta a pacientes
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/128612344_3298782720243692_8088094323656574553_n.jpg?_nc_cat=101&ccb=2&_nc_sid=730e14&_nc_eui2=AeF_EpTRqKc1AhE7NlZ53gON_FqWLbjP_b38WpYtuM_9vUkO0Rjk_f19J3Xu6ADoeaDF972vIPGElQolnuW54SXE&_nc_ohc=FS6H8PGelVQAX_v_8wp&_nc_ht=scontent.fntr8-1.fna&oh=e2f1b804738f2cc04032196006442bd0&oe=5FED301D)
### Disponibilidad de doctores
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/127664848_3298782803577017_1515066838287526617_n.jpg?_nc_cat=109&ccb=2&_nc_sid=730e14&_nc_eui2=AeECGooTP5r6JaxE9hKLGyZQedxTMcvZJb953FMxy9klv1N-SwkMBMEhBwfbD2hnPb4jJUc6E8t2aeBK5SMmV90e&_nc_ohc=fvkT6D7fAL8AX_URwBq&_nc_ht=scontent.fntr8-1.fna&oh=092372f7e23a077d9c1ae0cbeaf09ee7&oe=5FEA9614)
### Agendar una cita
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/127912034_3298782733577024_3452950322964738107_n.jpg?_nc_cat=101&ccb=2&_nc_sid=730e14&_nc_eui2=AeE71YtS3KEljlPz79TWIT-_O9G6HNJKOr870boc0ko6vzE2HeuNJ-0__D5GcFmCtehYS36n-SPiJIV7xe_7nXu_&_nc_ohc=adHHgLkcTAsAX-eKl8k&_nc_ht=scontent.fntr8-1.fna&oh=4df66ddb7b1ccc12bfc36b624fdc8c95&oe=5FEAD84B)
# Diagrama de Clases:
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/129167326_3298812643574033_2700213211534786256_n.jpg?_nc_cat=109&ccb=2&_nc_sid=730e14&_nc_eui2=AeHNTNSwhkZzzjD3rIzTgVILcT_Pv3S7XQ9xP8-_dLtdDymiDzUhLNLZmqK6XvKqBqeB4VVSt-L_ujPgzAxonWIV&_nc_ohc=hAPkDdwY32IAX-ZTJdZ&_nc_ht=scontent.fntr8-1.fna&oh=fbd6fbb87584696f1814d300010d4725&oe=5FEA920E)
## Clases:
## Cita. Se usa para almacenar la información de las citas, así como el doctor y paciente, la fecha y el estatus.
### Variables:
* Id
* Paciente
* Doctor
* Fecha
* Estatus
### Métodos
* Agregar
* Cancelar
* Terminar
## Doctor. Se usa para almacenar los datos de doctores y asignar citas.
### Variables:
* Id
* Nombre
* Apellido
### Métodos
* Agregar
* Borrar
* Agendar Cita
## Paciente. Se usa para almacenar la información de los pacientes y asignarles su cita.
### Variables:
* Id
* Nombre
* Apellido
### Métodos
* Agregar
* Borrar
* Visualizar
## Usuario. Se usa para entrar en el sistema.
### Variables:
* Id
* Username
* Password
### Métodos
* Login
* Logout
* Agregar
## EstatusCita. Se usa para asignarle un doctor y paciente, así como su fecha y un estatus.
### Variables:
* Id
* Estatus
* Descripción
# Diagrama de Componentes:
![](https://scontent.fntr8-1.fna.fbcdn.net/v/t1.0-9/127874936_3298816976906933_3623003969265398401_n.jpg?_nc_cat=106&ccb=2&_nc_sid=730e14&_nc_eui2=AeHD41UcHcQQJJONa5JnTsopk7XdSv6msp2Ttd1K_qaynfUEqpH1x79_hLfiBFpO_rTXhoGjO4krUqU7gO21ktus&_nc_ohc=NvbMJLxrZgMAX8Oi0xW&_nc_ht=scontent.fntr8-1.fna&oh=63f3aa6731d27d66aa6998bdeb23a920&oe=5FEC1976)
