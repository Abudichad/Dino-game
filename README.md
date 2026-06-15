import pygame
from sys import exit
import random
import iibjbj
from iibjbj import create_visual, text_object, get_image

pygame.init()
pygame.mixer.init()

screen = pygame.display.set_mode((900,600))
pygame.display.set_caption('Dino')
clock = pygame.time.Clock()

start_time = pygame.time.get_ticks()

movement = True
gravity = 0
move = 5
dino_surf, dino_rect, dino_mask = \
get_image(r"/home/mahk/Downloads/dino.png", 90, 50, (350, 385), True)

grass_surf, grass_rect = get_image(r'Hidden', 1000, 400, (450, 465))
sky_surf, sky_rect = get_image(r'Hidden', 900, 500, (450, 200))
dirt_surf, dirt_rect = get_image(r'Hidden', 900, 700, (450, 550))

gameover_txt, gameover_rect = text_object('Game Over', 'Arial', 60, 'Black', True, False, True, (450, 300))
restart_txt, restart_rect = text_object('Press R to Restart.', 'Arial', 40, 'Black', True, True, True, (450, 350))


red_surf, red_rect, red_mask = create_visual(30, 30, 'Red', (950, 400), True)
velocity_y = 0

gameover = False
is_jumping = False
running = True
restart = False

while running:
    screen.fill('black')
    
    screen.blit(dirt_surf, dirt_rect)
    screen.blit(sky_surf, sky_rect)   
    screen.blit(grass_surf, grass_rect)
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()
            exit() 

    keys = pygame.key.get_pressed() 
    if dino_rect.bottom >= 415:
        dino_rect.bottom = 415
        is_jumping = False
        gravity = 0

    if movement:
        if is_jumping == False:
            if keys[pygame.K_UP] or keys[pygame.K_SPACE]: 
                velocity_y = -7
                is_jumping = True
                gravity = 0.4
    
    if red_rect.left <= 0:
        red_surf, red_rect, red_mask = create_visual(30, 30, 'Red', (950, 395), True)

    if dino_rect.bottom <= 395:
        velocity_y += gravity
    red_rect.x -= move
    dino_rect.y += velocity_y

    offset_x = red_rect.x - dino_rect.x
    offset_y = red_rect.y - dino_rect.y

    if dino_mask.overlap(red_mask, (offset_x, offset_y)):
        gameover = True
        screen.blit(gameover_txt, gameover_rect)
        screen.blit(restart_txt,restart_rect)
        restart = True

    if gameover == True:
        movement = False
        move = 0
        gravity = 0
        velocity_y = 0
    else: 
        movement = True
        move = 5
    if restart:
        if keys[pygame.K_r]:
            gameover = False
            is_jumping = False
            dino_rect.bottom = 415
            restart = False
        
    if movement:
        current_time = pygame.time.get_ticks()
        if current_time - start_time >= 2000:
            move += random.randint(0,10)
            start_time = current_time

    screen.blit(red_surf, red_rect)
    screen.blit(dino_surf, dino_rect) 

    pygame.display.update()
    
    clock.tick(50)
