<svelte:head>
<link href=" https://cdn.jsdelivr.net/npm/air-datepicker@3.4.0/air-datepicker.min.css" rel="stylesheet">
</svelte:head>
<script>

	  import AirDatepicker from 'air-datepicker';
  import 'air-datepicker/air-datepicker.css';
  import localeEn from 'air-datepicker/locale/en'; 
  import { onMount } from 'svelte';
	let {dpInstance = $bindable(),engDate = $bindable(),calculateNextBirthday,reset} = $props();

	
	
onMount(() => {
 dpInstance = new AirDatepicker(engDate, {
      locale: localeEn,
      dateFormat: 'yyyy-MM-dd',
      autoClose: true,
    });
  });

</script>

<input type="text" class="border-green-500 rounded-lg border px-2 text-sm"  bind:this={engDate} placeholder="Select Your Birth Date"/>
<button onclick = {calculateNextBirthday} class="border  border-black cursor-pointer rounded-lg px-2 bg-green-400 text-sm">Check</button>
<button onclick = {reset} class="border text-white border-black cursor-pointer rounded-lg px-2 bg-red-400 text-sm">Reset</button>