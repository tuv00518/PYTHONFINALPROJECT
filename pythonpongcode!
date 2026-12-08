# PYTHONFINALPROJECT
# Brooklyn and Rinah's Pong game!

import turtle
import tkinter as tk

wind = turtle.Screen()
wind.title('PONGGAME')
wind.bgcolor('green')
wind.setup(width=800, height=600)
wind.tracer(0)

#def pongGame():


bar_A = turtle.Turtle()
bar_A.shape('square')
bar_A.color('white')
bar_A.shapesize(stretch_wid=5, stretch_len=1)
bar_A.penup()
bar_A.goto(-350, 0)

bar_B = turtle.Turtle()
bar_B.shape('square')
bar_B.color('white')
bar_B.shapesize(stretch_wid=5, stretch_len=1)
bar_B.penup()
bar_B.goto(350, 0)

image = tk.PhotoImage(file=r"C:\Users\Owner\Downloads\ball.gif")
small_image = image.subsample(16, 16)

wind.register_shape("small_ball", turtle.Shape("image", small_image))

ball = turtle.Turtle()
ball.shape("small_ball")
ball.penup()
ball.goto(0, 0)
ball_x = 0.15
ball_y = 0.15


sboard = turtle.Turtle()
sboard.shape('square')
sboard.color('white')
sboard.penup()
sboard.hideturtle()
sboard.goto(0, 260)
score_a = 0
score_b = 0
sboard.write("Player A: 0 Player B: 0", align = "center", font=('Courier', 24, 'normal'))


def startGame():
    sboard.goto(0, 100)
    sboard.write("BK and Rinah Pong", align="center", font=("courier", 40, "normal"))
    sboard.goto(0, 60)
    sboard.write("S to Start Game", align="center", font=("courier", 40, "normal"))
    wind.listen()
    wind.onkeypress(beginGame, 's')
    wind.update()
    
def beginGame():
    sboard.clear()
    ball.showturtle()
    update_score()
    pongGame()
    
def update_score():
            sboard.clear()
            sboard.goto(0, 260)
            sboard.write(
                f"Player A: {score_a} Player B: {score_b}",
                align="center",
                font=("courier", 24, "normal"))


def pongGame():
    global score_a, score_b,ball_x, ball_y
    def bar_A_up():
        y = bar_A.ycor()
        y += 50
        bar_A.sety(y)
    def bar_A_down():
        y = bar_A.ycor()
        y -= 50
        bar_A.sety(y)
    def bar_B_up():
        y = bar_B.ycor()
        y += 50
        bar_B.sety(y)
    def bar_B_down():
        y = bar_B.ycor()
        y -= 50
        bar_B.sety(y)


    wind.listen()
    wind.onkeypress(bar_A_up, 'w')
    wind.onkeypress(bar_A_down, 's')
    wind.onkeypress(bar_B_up, 'Up')
    wind.onkeypress(bar_B_down, 'Down')
    wind.onkeypress(pongGame, 'r')



    while True:
        wind.update()

        ball.setx(ball.xcor() + ball_x)
        ball.sety(ball.ycor() + ball_y)

        if ball.ycor() > 290:
            ball.sety(290)
            ball_y *= -1
        elif ball.ycor() < -290:
            ball.sety(-290)
            ball_y *= -1

    

        
        if ball.xcor() > 350:
            score_a += 1
            update_score()
            ball.goto(0, 0)
            ball_x *= -1
       
        if ball.xcor() < -350:
            score_b += 1
            update_score()
            ball.goto(0, 0)
            ball_x *= -1
        if score_a == 3 or score_b == 3:
            game_over()
            break

        if ball.xcor() < -340 and ball.ycor() < bar_A.ycor() + 50 and ball.ycor() > bar_A.ycor() - 50:
            ball_x *= -1
        elif ball.xcor() > 340 and ball.ycor() < bar_B.ycor() + 50 and ball.ycor() > bar_B.ycor() - 50:
            ball_x *= -1

def game_over():
    global score_a, score_b
    sboard.goto(0, 100)
    sboard.write("GOOD GAME", align="center", font=("courier", 40, "normal"))
    ball.hideturtle()
    wind.update()
    wind.onkeypress(reset_game, 'r')

def reset_game():
    global score_a, score_b
    score_a = 0
    score_b = 0
    ball.showturtle()
    ball.goto(0, 0)
    sboard.clear()
    sboard.goto(0, 260)
    sboard.write("Player A: 0 Player B: 0", align="center", font=('Courier', 24, 'normal'))
    pongGame()

startGame()
# pongGame()

wind.mainloop()
wind.exitonclick()
