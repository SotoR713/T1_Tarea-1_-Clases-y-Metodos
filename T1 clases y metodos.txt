class motocicletas:
    def __init__(self, marca, cilindrada, modelo,velocidad=0):
        self.marca = marca
        self.cilindrada = cilindrada
        self.modelo = modelo
        self.velocidad = velocidad


# metodo para calcular la velocidad tomando en cuenta el tiempo que hizo entre 2 puntos
    def calcularVelocidad(self,distancia, tiempo):
        self.velocidad = distancia / tiempo

# metodo para revisar si la velocidad alcanzada supera el limite de velocidad
    def velocimetro(self, velocidadMaxima):
        if self.velocidad > velocidadMaxima:
            print(f"Velocidad {self.velocidad} pasa el limite de {velocidadMaxima} por {self.velocidad-velocidadMaxima} - Exceso de velocidad❗❗❗")
        else:
            print(f"Velocidad {self.velocidad} esta dentro del limite de {velocidadMaxima} aun por {velocidadMaxima-self.velocidad} - Velocidad adecuada✔️✔️✔️")

# metodo para mostrar un resumen de la moto, asi como de los calculos anteriores
    def resumen(self, color):
        print(f"la moto {color}, modelo {self.modelo} y marca {self.marca}")
        print(f"tiene un motor de {self.cilindrada}cc")
        print(f"alcanzo la velocidad de {self.velocidad} km/h en la pista")

# creacion de objetos
moto1 = motocicletas("yamaha", 1000, "R1")
moto2 = motocicletas("honda", 600, "CBR600")
moto3 = motocicletas("kawasaki", 750, "Ninja")

moto1.calcularVelocidad(300, 2)
moto1.velocimetro(120)
moto1.resumen("negro")

moto2.calcularVelocidad(250, 2)
moto2.velocimetro(120)
moto2.resumen("blanca")

moto3.calcularVelocidad(275, 2)
moto3.velocimetro(120)
moto3.resumen("roja")