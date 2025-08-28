<script>
import {updateParams} from '@roxi/routify'



function update() {
    $updateParams(() => ({test: 1}))
}
</script>




<button on:click={update} > Click Me and watch the url change back to previous url </button>
