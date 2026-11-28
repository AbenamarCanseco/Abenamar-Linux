<script>
import WebVM from '$lib/WebVM.svelte';
import AbenamarLab from '$lib/AbenamarLab.svelte';
import * as configObj from '/config_terminal';
import { tryPlausible } from '$lib/plausible.js';
function handleProcessCreated(processCount)
{
	// Log the first 5 processes, to get an idea of the level of interaction from the public
	if(processCount <= 5)
	{
		tryPlausible(`Process started: ${processCount}`);
	}
}
</script>

<svelte:head><title>Abenamar-Linux | Lab 2.0</title></svelte:head>

<WebVM configObj={configObj} processCallback={handleProcessCreated} cacheId="blocks_terminal_v2_lab">
	<p>Looking for a complete desktop experience? Try the new <a class="underline" href="/alpine.html" target="_blank">Alpine Linux</a> graphical WebVM</p>
</WebVM>

<AbenamarLab />
