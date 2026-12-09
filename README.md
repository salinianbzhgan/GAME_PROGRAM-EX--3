# GAME_PROGRAM-EX--3
```
## NAME : SALINI A
## REG NO: 212223220091
```
# Aim:

To Change the third-person character mesh and add animations

# Procedure:

1. Prepare your new character mesh and animations.

2. Create or import a new character mesh with its associated skeleton.

3. Make sure you have animations for your character, such as idle, walk, run, jump, etc. These animations should be compatible with the new character mesh and have the same skeleton hierarchy.

4. Open your project in Unreal Engine Editor.

5. Locate the Third Person Character Blueprint:
   - In the Content Browser, navigate to the folder where your Third Person Character Blueprint is located. By default, it's usually located in the "Blueprints" folder.

6. Open the Third Person Character Blueprint:
   - Double-click on the Third Person Character Blueprint to open it in the Blueprint Editor.

7. Replace the character mesh:
   - In the Blueprint Editor, select the existing character mesh component (usually named "Mesh").
   - In the Details panel on the right-hand side, find the "Skeletal Mesh" property.
   - Click on the dropdown arrow next to "Skeletal Mesh" and select your new character mesh.

8. Configure the character skeleton:
   - If your new character mesh has a different skeleton from the default Third PersonCharacter Blueprint, you need to set up the new skeleton.
   - In the Details panel, find the "Animation Mode" property and set it to "Use Animation Blueprint."
   - Click the dropdown arrow next to "Animation Blueprint" and select or create an animation blueprint matching your new character's skeleton.

9. Assign animations to the animation blueprint:
   - If you created a new animation blueprint, open it in the Blueprint Editor.
   - Inside the animation blueprint, you can set up the animations for your character.
   - Find the "Animation" section or graph, and add animation nodes for each animation you want to use.
   - Configure the animation nodes with the appropriate animations for your character.

10. Save your changes:
    - Save the Third Person Character Blueprint and the Animation Blueprint.

11. Test the character:
    - Close the Blueprint Editor and go back to the main Unreal Engine Editor.
    - Play the game or simulate it to see the changes you made to the character.

# Output:
<img width="843" height="577" alt="image" src="https://github.com/user-attachments/assets/173d3bb9-0bef-4c34-abf6-4f08b7e4f8b6" />
<img width="476" height="420" alt="image" src="https://github.com/user-attachments/assets/702b0547-931d-4bb6-89e6-43d76dd3b527" />
<img width="1541" height="912" alt="image" src="https://github.com/user-attachments/assets/84583df5-592a-4914-a60e-6bdfb503fc63" />


# Result:

Changing the third-person character mesh and adding animations is implemented Successfully.
