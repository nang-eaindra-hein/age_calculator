<script lang='ts'>
  	import DatePicker from "../lib/date.svelte";
    let currentDate = new Date();
    let currentYear = '';
    let currentMonth = '';
    let currentDay = '';
    let countdownMonth = '';
    let countdownDay = '';
    let nextBirthday = '';
    let dpInstance: any;
    let engDate :any;
    
    function formatDateTime(date:any){
        if (!date) return "Not Selected";
        return date.toLocaleDateString();
    }
    //reset func
    function reset(){
        dpInstance.clear();
        currentYear = currentMonth = currentDay = countdownDay = countdownMonth = ' ';
    }
//submit function
    function calculateNextBirthday(){
        if (!dpInstance || !dpInstance.selectedDates || dpInstance.selectedDates.length === 0)
    {
        nextBirthday = "please select your birthday"
        currentYear =  currentMonth = currentDay = " "
        countdownDay = countdownMonth = ' '
        return;
    }


     const today = new Date();
    const birthDate = dpInstance.selectedDates[0];
   
    const inputYear = birthDate.getFullYear();
    const inputMonth = birthDate.getMonth() + 1;
    const inputDay = birthDate.getDate();


//not yet born
    if (birthDate > today){
        currentYear = "Invalid"
        currentMonth = "Invalid"
        currentDay = "Invalid"
        nextBirthday = "You are not born yet."
        countdownDay = countdownMonth = ' '
        return;
    }

    //cal age
    let years = today.getFullYear() - inputYear;
    let months = today.getMonth() - (inputMonth -1);
    let days = today.getDate()  - inputDay;

    if (days<0){
        const prevMonthDate = new Date(today.getFullYear(),today.getMonth(),0);
        days += prevMonthDate.getDate();
        months -= 1;
    }

    if(months<0){
        months += 12;
        years -=1;
    }
    currentYear = years.toString();
    currentMonth = months.toString();
    currentDay = days.toString();

    //cal next birthday
    let next = new Date(today.getFullYear(),inputMonth -1,inputDay)
    if (next <= today){
        next.setFullYear(today.getFullYear() + 1)
    }
    nextBirthday = next.toLocaleDateString();

    //countdown
    let diffMonths = (next.getFullYear() - today.getFullYear())*12 + (next.getMonth() - today.getMonth());
    let diffDays = next.getDate() - today.getDate();

    if (diffDays < 0){
        const prevMonthDateOfNext = new Date(next.getFullYear(),next.getMonth(),0);
        diffDays += prevMonthDateOfNext.getDate();
        diffMonths -=1;
    }
    countdownDay = diffDays.toString();
    countdownMonth = diffMonths.toString();

    }


     
</script>

<div class="border bg-amber-50 rounded-lg p-5 space-y-2 absolute top-70 left-130 ">
<div class="flex justify-center text-lg italic">Calculate your next birthday!</div>

<p>Today is: {formatDateTime(currentDate)}</p>
<div>You are now : {currentYear} year/ {currentMonth} month/ {currentDay} day </div>
<div> Your Next birthday is : {nextBirthday}</div>
<div> It is next {countdownMonth} month/ {countdownDay} day</div>
<DatePicker bind:dpInstance {calculateNextBirthday} bind:engDate {reset}/>

</div>