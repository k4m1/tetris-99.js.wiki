All of the logic that governs how the game is supposed to play works on these variables in the player class. This way as players each individually progress in the match their own points and game speeds will be appropriately adjusted. The logic that handles rotation and "T spinning" is simple matrix manipulation and when collision checks to "lock in" the position of the blocks and update the play area matrix.

`constructor(tetris) {`
        `this.DROP_SLOW = 1000;`
        `this.DROP_FAST = 50;`

        `this.events = new Events;`
        `this.tetris = tetris;`
        `this.playSpace = tetris.playSpace;`

        `this.dropCounter = 0;`
        `this.dropInterval = this.DROP_SLOW;`

        `this.pos = { x: 0, y: 0 };`
        `this.matrix = null;`
        `this.score = 0;`

        `this.reset();`
    `}`



     `rotate = dir => {`
        `const pos = this.pos.x;`
        `let offset = 1;`
        `this._rotateMatrix(this.matrix, dir);`
        `while (this.playSpace.collide(this)) {`
            `this.pos.x += offset;`
            `offset = -(offset + (offset > 0 ? 1 : -1));`
            `if (offset > this.matrix[0].length) {`
                `this._rotateMatrix(this.matrix, -dir);`
                `this.pos.x = pos;`
                `return;`
            `}`
        `}`
        `this.events.emit('matrix', this.matrix);`
    `}`

