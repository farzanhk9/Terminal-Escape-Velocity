# A fast-paced reflex game. Catch the target before it moves!
import random
import time
import os

def play_game():
    score = 0
    print("🎮 Catch the 'X'! You have 1 second per move.")
    time.sleep(2)
    
    try:
        while True:
            os.system('cls' if os.name == 'nt' else 'clear')
            grid = ["-"] * 20
            target_pos = random.randint(0, 19)
            grid[target_pos] = "X"
            
            print(f"Score: {score}")
            print("".join(grid))
            
            start_time = time.time()
            guess = input("Enter position (0-19): ")
            elapsed = time.time() - start_time
            
            if elapsed < 1.5 and guess == str(target_pos):
                score += 1
                print("🎯 HIT!")
            else:
                print(f"💥 GAME OVER! The 'X' was at {target_pos}")
                break
    except KeyboardInterrupt:
        print("\nExiting...")

if __name__ == "__main__":
    play_game()
