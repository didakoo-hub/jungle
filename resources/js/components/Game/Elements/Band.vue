<template>
    <g class="band">
        <rect :x="band.x" :y="band.y" :width="band.width" :height="band.height" :fill="band.background" />
        <text
            v-if="line"
            :x="(span - textLength) / 2"
            :y="band.baseline"
            :fill="band.fill"
            font-family="monospace"
            :font-size="FONT"
            :textLength="textLength"
            lengthAdjust="spacing"
        >{{ line }}</text>
    </g>
</template>
<script>
import { abbreviate } from "../../../game/identity.js";

const FONT = 14;
const MONO_ADVANCE = 0.6;

export default {
    props: {
        band: {
            type: Object,
            required: true,
        },
        span: {
            type: Number,
            required: true,
        },
    },
    data() {
        return { FONT };
    },
    computed: {
        line() {
            if (!this.band.address) return "";
            const who = abbreviate(this.band.address);
            if (!Number.isInteger(this.band.matchTokens)) return who;
            return `${who} (TOKENS: ${this.band.matchTokens})`;
        },
        textLength() {
            return this.line.length * FONT * MONO_ADVANCE;
        },
    },
};
</script>
