import os
import pygame
from threading import Thread, Timer
from time import sleep
from pyautogui import *
from win32api import GetUserName

try:
    os.makedirs(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp')
except FileExistsError:
    pass


if not os.path.isfile(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Music.txt'):
    open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Music.txt', 'a').close()

if not os.path.isfile(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Path.txt'):
    open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Path.txt', 'a').close()


def interval(func, sec):
    def wrapper():
        func()
        interval(func, sec)

    threader = Timer(sec, wrapper)
    threader.start()


walker = os.walk(r'C:/Users')


def indexer():
    f = open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Music.txt', 'w')
    path = open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Path.txt', 'w')
    for v in walker:
        for g in v[2]:
            try:
                if g.endswith('.mp3'):
                    f.write(f'{g}\n')
                    path.write(f'{v[0]}\n')
            except UnicodeEncodeError:
                pass
    f.close()
    path.close()


with open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Music.txt', 'r') as reader:
    read = reader.read()
    if len(read) <= 10:
        print('Some changes are found. Reindexing...')
        thread = Thread(target=indexer())
        thread.start()
    else:
        print('Indexed Data Loaded!')
        interval(func=lambda: Thread(target=indexer()).start(), sec=10)

opener = open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Music.txt', 'r')
reader = opener.readlines()

while True:

    user_search = input('Search Music : ')

    s = []

    var = 0

    for z in reader:
        if user_search.title() in z or user_search.lower() in z or user_search.upper() in z:
            print(f'Song : ', z)
            s.append(z[0:len(z) - 1])
            break
        var += 1

    next_list = []

    for e in reader:
        if user_search.title() in e:
            next_list.append(e)

    clone = next_list[1:]

    for i in clone:
        print('Songs : ', i)

    opener.close()

    path_opener = open(f'C:/Users/{GetUserName()}/Documents/Instant Music/temp/Path.txt', 'r')

    string_var = ''

    lst = []

    for i in range(var + 1):
        reader_var = path_opener.readline()
        lst.append(str(reader_var))

    # filtering list
    new_lst = []
    for i in lst:
        value = (len(i) - 1)
        new_lst.append(i[0:value])

    try:
        pygame.mixer.init()
        pygame.mixer.music.load(f'{new_lst[-1]}/{s[0]}')
        pygame.mixer.music.set_volume(1)
        pygame.mixer.music.play()
        print(f'\nPlaying {s[0]}\n')

    except IndexError:
        print("\nCouldn't find this song!")

    except pygame.error:
        pass
        continue
