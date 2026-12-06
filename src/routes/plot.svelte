<script lang="ts">
    let formula = $state<Expression>()
    let canvas: HTMLCanvasElement;

    type Expression = {
        type: "x"
    } | {
        type: "constant",
        constant: number
    } | {
        type: "function",
        name: string,
        args: Expression[]
    } | {
        type: "neg",
        expr: Expression
    } | {
        type: "add",
        left: Expression,
        right: Expression
    } | {
        type: "sub",
        left: Expression,
        right: Expression
    } | {
        type: "mul",
        left: Expression,
        right: Expression
    } | {
        type: "div",
        left: Expression,
        right: Expression
    }

    const DIGIT = /^[0-9]$/;
    const ALNUM = /^[a-zA-Z0-9_]$/;

    const STANDARD: Record<string, (args: number[]) => number | undefined> = {
        ["pi"]: (args) => {
            if (args.length == 0) {
                return Math.PI;
            }
            return undefined;
        },
        ["e"]: (args) => {
            if (args.length == 0) {
                return Math.E;
            }
            return undefined;
        },
        ["sin"]: (args) => {
            if (args.length == 1) {
                return Math.sin(args[0])
            }
            return undefined;
        },
        ["cos"]: (args) => {
            if (args.length == 1) {
                return Math.cos(args[0])
            }
            return undefined;
        },
        ["min"]: (args) => {
            if (args.length == 2) {
                return Math.min(args[0], args[1])
            }
            return undefined;
        },
        ["max"]: (args) => {
            if (args.length == 2) {
                return Math.max(args[0], args[1])
            }
            return undefined;
        }
    }

    $effect(() => {
        const context = canvas.getContext("2d");
        if (context !== null) {
            if (formula !== undefined) {
                let previous: number;
                let x = 0;
                function render(t: number) {
                    context!.strokeStyle = "#fff49f";
                    context?.clearRect(0, 0, canvas.width, canvas.height);
                    for (let xx = 0; xx < 128; xx++) {
                        const dx = x - 128 + (0.1 * xx);
                        const dy = evaluate(formula!, dx);
                        if (dy !== undefined) {
                            if (xx > 0) {
                                context?.lineTo(xx * (canvas.height / 128), dy * -10 + canvas.height / 2)
                                continue;
                            }
                            context?.beginPath();
                            context?.moveTo(xx * (canvas.height / 128), dy * -10+ canvas.height / 2);
                            continue;
                        }
                        return undefined;
                    }
                    context?.stroke();
                    x += 0.05;
                    previous = requestAnimationFrame(render)
                }
                previous = requestAnimationFrame(render)
                return () => cancelAnimationFrame(previous);
            }
        }
    })

    function onInput(event: Event & { currentTarget: HTMLInputElement }) {
        const element = event.currentTarget;
        const reader = new Reader(element.value);
        const expression = readExpression(reader, PREC_ALL);
        if (expression !== undefined) {
            formula = expression;
            return;
        }
        element.setCustomValidity("Wrong!");
        return;
    }

    function evaluate(expression: Expression, x: number): number | undefined {
        if (expression.type == "function") {
            if (Object.hasOwn(STANDARD, expression.name)){
                const buffer: number[] = [];
                for (const argument of expression.args) {
                    const n = evaluate(argument, x);
                    if (n !== undefined) {
                        buffer.push(n);
                        continue;
                    }
                    return undefined;
                }
                return STANDARD[expression.name](buffer);
            }
            return undefined;
        }
        if (expression.type == "neg") {
            const n = evaluate(expression.expr, x);
            if (n !== undefined) {
                return -n;
            }
            return undefined;
        }
        if (expression.type == "add") {
            const n = evaluate(expression.left, x);
            if (n !== undefined) {
                const m = evaluate(expression.right, x);
                if (m !== undefined) {
                    return n + m;
                }
                return undefined;
            }
            return undefined;
        }
        if (expression.type == "sub") {
            const n = evaluate(expression.left, x);
            if (n !== undefined) {
                const m = evaluate(expression.right, x);
                if (m !== undefined) {
                    return n - m;
                }
                return undefined;
            }
            return undefined;
        }
        if (expression.type == "mul") {
            const n = evaluate(expression.left, x);
            if (n !== undefined) {
                const m = evaluate(expression.right, x);
                if (m !== undefined) {
                    return n * m;
                }
                return undefined;
            }
            return undefined;
        }
        if (expression.type == "div") {
            const n = evaluate(expression.left, x);
            if (n !== undefined) {
                const m = evaluate(expression.right, x);
                if (m !== undefined) {
                    return n / m;
                }
                return undefined;
            }
            return undefined;
        }
        if (expression.type == "constant") {
            return expression.constant;
        }
        if (expression.type == "x") {
            return x;
        }
        return undefined;
    }

    const PREC_NONE = 0;
    const PREC_MUL  = 1;
    const PREC_ADD  = 2;
    const PREC_ALL  = 3;

    function readExpression(reader: Reader, precedence: number): Expression | undefined {
        if (reader.skipSpace()) {
            if (reader.readSyntax('(')) {
                const expression = readExpression(reader,PREC_ALL);
                if (expression !== undefined) {
                    if (reader.readSyntax(')')) {
                        return expression;
                    }
                    return undefined;
                }
                return undefined;
            }
            if (reader.readWord('x')) {
                return readSecondary(reader, { type: "x" }, precedence);
            }
            if (reader.readSyntax('-')) {
                const expression = readExpression(reader, precedence)
                if (expression !== undefined)
                    return {
                        type: "neg",
                        expr: expression
                    }
                return undefined;
            }
            if (DIGIT.test(reader.peek()!)) {
                const constant = readConstant(reader);
                if (constant !== undefined)
                    return readSecondary(reader, {
                        type: "constant",
                        constant: constant
                    }, precedence);
                return undefined;
            }
            const identifier = reader.readIdentifier();
            if (identifier !== undefined) {
                if (reader.readSyntax('(')) {
                    const buffer: Expression[] = []
                    if (reader.readSyntax(')')) {
                        return readSecondary(reader, {
                            type: "function",
                            name: identifier,
                            args: buffer
                        }, precedence)
                    }
                    while (reader.skipSpace()) {
                        const expression = readExpression(reader, PREC_ALL);
                        if (expression !== undefined) {
                            buffer.push(expression);
                            if (reader.readSyntax(')')) {
                                return readSecondary(reader, {
                                    type: "function",
                                    name: identifier,
                                    args: buffer
                                }, precedence)
                            }
                            if (reader.readSyntax(',')) {
                                continue;
                            }
                            return undefined;
                        } 
                        return undefined;
                    }
                    return undefined;
                }
                return readSecondary(reader, {
                    type: "function",
                    name: identifier,
                    args: []
                }, precedence)
            }
            return undefined;
        }
        return undefined;
    }

    function readSecondary(reader: Reader,
                           primary: Expression,
                           precedence: number): Expression | undefined {
        if (precedence >= PREC_MUL && reader.readSyntax('*')) {
            const expression = readExpression(reader, PREC_MUL);
            if (expression !== undefined) {
                return readSecondary(reader, {
                    type: "mul",
                    left: primary,
                    right: expression
                }, precedence)
            }
            return undefined;
        }
        if (precedence >= PREC_MUL && reader.readSyntax('/')) {
            const expression = readExpression(reader, PREC_MUL);
            if (expression !== undefined) {
                return readSecondary(reader, {
                    type: "div",
                    left: primary,
                    right: expression
                }, precedence)
            }
            return undefined;
        }
        if (precedence >= PREC_ADD && reader.readSyntax('+')) {
            const expression = readExpression(reader, PREC_ADD);
            if (expression !== undefined) {
                return readSecondary(reader, {
                    type: "add",
                    left: primary,
                    right: expression
                }, precedence)
            }
            return undefined;
        }
        if (precedence >= PREC_ADD && reader.readSyntax('-')) {
            const expression = readExpression(reader, PREC_ADD);
            if (expression !== undefined) {
                return readSecondary(reader, {
                    type: "sub",
                    left: primary,
                    right: expression
                }, precedence)
            }
            return undefined;
        }
        return primary;
    }

    function readConstant(reader: Reader): number | undefined {
        const buffer: string[] = [];
        while (reader.canRead()) {
            const c = reader.peek()!;
            if (c == '.' || DIGIT.test(c)) {
                buffer.push(c);
                reader.read();
                continue;
            }
            break;
        }
        const constant = Number.parseFloat(buffer.join(''));
        return isNaN(constant) ? undefined : constant;
    }

    class Reader {

        private readonly source: string;
        private position: number;

        constructor(source: string) {
            this.source = source;
            this.position = 0;
        }

        peek(): string | undefined {
            const point = this.source.codePointAt(this.position)
            if (point !== undefined) {
                return String.fromCodePoint(point)
            }
            return undefined
        }

        read(): string | undefined {
            const point = this.peek();
            if (point !== undefined) {
                this.position += point.length;
                return point;
            }
            return undefined;
        }

        readOnly(seq: string): boolean {
            if (this.isAt(seq)) {
                this.position += seq.length;
                return true;
            }
            return false;
        }

        readSyntax(seq: string): boolean {
            const position = this.remember();
            if (this.skipSpace()) {
                if (this.readOnly(seq)) {
                    return true;
                }
                this.backtrack(position);
                return false;
            }
            this.backtrack(position);
            return false;
        }

        readWord(seq: string): boolean {
            const position = this.remember();
            if (this.skipSpace()) {
                const identifier = this.readIdentifier();
                if (identifier == seq) {
                    return true;
                }
                this.backtrack(position);
                return false;
            }
            this.backtrack(position);
            return false;
        }

        readIdentifier(): string | undefined {
            const buffer: string[] = [];
            while (this.canRead()) {
                const c = this.peek()!;
                if (ALNUM.test(c)) {
                    buffer.push(c);
                    this.read();
                    continue;
                }
                break;
            }
            if (buffer.length > 0) {
                return buffer.join('');
            }
            return undefined;
        }
        
        isAt(seq: string): boolean {
            for (let i = 0, j = this.position; i < seq.length; i++, j++) {
                if (j < this.source.length) {
                    if (seq[i] === this.source[j])
                        continue;
                    return false;
                }
                return false;
            }
            return true;
        }

        skipSpace(): boolean {
            while (this.canRead()) {
                const c = this.peek();
                if (c == '\x20' || c == '\t' || c == '\n' || c == '\r') {
                    this.read();
                    continue;
                }
                return true;
            }
            return false;
        }

        canRead(): boolean {
            return this.position < this.source.length;
        }

        backtrack(position: number): this {
            this.position = position;
            return this;
        }

        remember(): number {
            return this.position;
        }
    }
</script>

<div>
    <canvas width="512" height="512" bind:this={canvas}></canvas>
    <input oninput={onInput}>
</div>

<style>

</style>