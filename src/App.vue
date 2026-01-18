<script setup>
import { reactive, ref, onMounted } from 'vue';

const city = ref('Amsterdam');
const newCity = ref('');

const weatherData = reactive({
  temp: null,
  humidity: null,
  windSpeed: null,
  pressure: null,
  visibility: null,

});

function calculateFahrenheitAndKelvin() {
  if (weatherData.temp !== null) {
    weatherData.tempFah = (weatherData.temp * 9 / 5) + 32;
    weatherData.tempKel = weatherData.temp + 273.15;
  }
}

const unit = ref('Celsius');

function fahrenheit() {
  unit.value = 'Fahrenheit';
  console.log(unit.value);
}
function kelvin() {
  unit.value = 'Kelvin';
  console.log(unit.value);
}
function celsius() {
  unit.value = 'Celsius';
  console.log(unit.value);
}


async function getWeatherData() {
  city.value = newCity.value ? newCity.value : city.value;
  newCity.value = '';
  try {
    const response = await fetch(`https://api.weatherapi.com/v1/current.json?key=aa276fbd616d47a9b2482011261701&q=${city.value}`);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();
    weatherData.temp = data.current.temp_c;
    weatherData.humidity = data.current.humidity;
    weatherData.windSpeed = data.current.wind_kph;
    weatherData.pressure = data.current.pressure_mb;
    weatherData.visibility = data.current.vis_km;
    console.log(data);
    calculateFahrenheitAndKelvin()
  } catch (error) {
    alert("Error: No API response!")
    console.error('Fetch error:', error);
  }
}

onMounted(() => {
  getWeatherData();
});

</script>

<template>
  <div class="w-[80%] flex flex-row ">
    <input type="text" placeholder="Enter a City" class="font-lg font-light text-3xl text-deep-brown border-b w-full"
      v-model="newCity" @keydown.enter="getWeatherData">
    <img src="@/assets/search.svg" class="cursor-pointer w-8" @click="getWeatherData">
  </div>
  <div class="font-lg text-deep-brown text-center flex flex-col items-center gap-4 w-160">
    <div>
      <p class="text-[280px] font-bold leading-none">{{ unit === "Celsius" ? weatherData.temp?.toFixed(1) :
        unit === "Fahrenheit" ? weatherData.tempFah?.toFixed(1) : weatherData.tempKel?.toFixed(1) }}<span
          class="font-light">{{ unit === "Celsius" ? `°C` :
            unit === "Fahrenheit" ? `°F` : `K` }}</span>
      </p>
      <div class="flex flex-row gap-3 justify-center">
        <button class="cursor-pointer border-b" @click="celsius">Celsius</button>
        <button class="cursor-pointer border-b" @click="fahrenheit">Fahrenheit</button>
        <button class="cursor-pointer border-b" @click="kelvin">Kelvin</button>
      </div>
    </div>
    <p class="text-6xl">{{ city }}</p>
    <hr class="w-full">
    <ul class="text-4xl text-start">
      <li>Relative Humidity : {{ weatherData.humidity }} %</li>
      <li>Atmospheric Pressure : {{ weatherData.pressure }} Millibars</li>
      <li>Visibility : {{ weatherData.visibility }} kilometres</li>
      <li>Wind Speed : {{ weatherData.windSpeed }} km/h</li>
    </ul>
  </div>
  <h1 class="text-center text-2xl font-lg">A simple Weather Report Site to test Vue and API calls</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
  <p>All weather data is gotten from <a href="https://www.weatherapi.com/" class="border-b font-bold cursor-pointer"
      target="_blank" rel="noopener">weatherapi.com</a></p>
</template>

<style scoped></style>
