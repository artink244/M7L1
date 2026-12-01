# M7L3


WIDTH = 600
HEIGHT = 400

TITLE = "Clique Ecológico"
FPS = 30

# Objetos
background = Actor('background')
tree = Actor('tree', (400, 230))
bonus_1 = Actor("bonus", (100, 100))
bonus_2 = Actor("bonus", (100, 200))
bonus_3 = Actor("bonus", (100, 300))

# Variáveis
clicks = 0
money = 0
damage = 1

convert = 5

price2 = 25
price_people = 50
price_eolica = 100
usina = 150

upgrades = 0

people = False
eolica = False
hidreletrica = False

# Desenhando os gráficos
def draw():
    background.draw()
    tree.draw()
    screen.draw.text("Dinheiro: " + str(money), center=(480, 30), color="green", fontsize=25)
    screen.draw.text("Cliques: " + str(clicks), center=(480, 60), color="black", fontsize=25)
    bonus_1.draw()
    screen.draw.text("Converter cliques", center=(100, 65), color="black", fontsize=18)
    screen.draw.text("5 cliques = 1 dinheiro", center=(100, 130), color="black", fontsize=14)
    bonus_2.draw()
    screen.draw.text("Upgrade de clique", center=(100, 165), color="black", fontsize=18)
    screen.draw.text("Preço: " + str(price2), center=(100, 230), color="black", fontsize=16)
    screen.draw.text("Nível: " + str(upgrades) + "/5", center=(100, 250), color="black", fontsize=16)
    bonus_3.draw()
    screen.draw.text("Contratar pessoas", center=(100, 265), color="black", fontsize=18)
    screen.draw.text("Preço: " + str(price_people), center=(100, 330), color="black", fontsize=16)
    screen.draw.text("Eólica: " + str(eolica), center=(450, 300), color="black", fontsize=16)
    screen.draw.text("Hidrelétrica: " + str(hidreletrica), center=(450, 330), color="black", fontsize=16)

def for_bonus_1():
    global money
    money += 1


def for_bonus_2():
    global money
    money += 3


def on_mouse_down(button, pos):
    global clicks, money, damage, price2, upgrades
    global people, eolica, hidreletrica

    if button == mouse.LEFT:
        
        if tree.collidepoint(pos):
            clicks += damage
        
        elif bonus_1.collidepoint(pos):
            if clicks >= convert:
                clicks -= convert
                money += 1

        elif bonus_2.collidepoint(pos):
            if money >= price2 and upgrades < 5:
                money -= price2
                damage += 1
                upgrades += 1
                price2 += 10

        elif bonus_3.collidepoint(pos):
            if money >= price_people and people == False:
                money -= price_people
                people = True
                schedule_interval(for_bonus_1, 2)

        elif pos[0] > 300 and pos[1] > 200 and pos[1] < 320:
            if money >= price_eolica and eolica == False:
                money -= price_eolica
                eolica = True
                schedule_interval(for_bonus_1, 2)

        elif pos[0] > 300 and pos[1] > 320:
            if money >= usina and hidreletrica == False:
                money -= usina
                hidreletrica = True
                schedule_interval(for_bonus_2, 2)

def update():
    global money

    if people and eolica and hidreletrica and upgrades == 5:
        print("Todos os bônus foram desbloqueados!")
