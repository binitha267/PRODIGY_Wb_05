<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Weather App - Current Weather Conditions</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.4.0/css/all.min.css">
    <style>
        body {
            background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
            min-height: 100vh;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        .weather-card {
            backdrop-filter: blur(10px);
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
        }
        
        .weather-icon {
            animation: float 3s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        
        .temperature-text {
            background: linear-gradient(45deg, #fff, #f1c40f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .forecast-card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(5px);
            transition: all 0.3s ease;
        }
        
        .forecast-card:hover {
            background: rgba(255, 255, 255, 0.25);
            transform: translateY(-5px);
        }
        
        .loading-spinner {
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        
        .weather-details {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(8px);
        }
        
        .search-container {
            background: rgba(255, 255, 255, 0.2);
            backdrop-filter: blur(10px);
        }
    </style>
</head>
<body class="p-4">
    <div class="max-w-6xl mx-auto">
        <!-- Header -->
        <div class="text-center mb-8">
            <h1 class="text-4xl md:text-6xl font-bold text-white mb-4">
                <i class="fas fa-cloud-sun mr-4"></i>Weather App
            </h1>
            <p class="text-xl text-white opacity-90">Get current weather conditions and forecasts</p>
        </div>

        <!-- Search Section -->
        <div class="search-container rounded-2xl p-6 mb-8">
            <div class="flex flex-col md:flex-row gap-4 items-center justify-center">
                <div class="flex-1 max-w-md">
                    <div class="relative">
                        <input type="text" id="locationInput" placeholder="Enter city name..." 
                               class="w-full px-4 py-3 rounded-xl border-0 bg-white/20 text-white placeholder-white/70 backdrop-blur-sm focus:ring-2 focus:ring-white/50 focus:outline-none">
                        <i class="fas fa-search absolute right-3 top-3 text-white/70"></i>
                    </div>
                </div>
                <button onclick="searchWeather()" 
                        class="px-6 py-3 bg-white/20 text-white rounded-xl hover:bg-white/30 transition-all duration-300 backdrop-blur-sm">
                    <i class="fas fa-search mr-2"></i>Search
                </button>
                <button onclick="getCurrentLocation()" 
                        class="px-6 py-3 bg-white/20 text-white rounded-xl hover:bg-white/30 transition-all duration-300 backdrop-blur-sm">
                    <i class="fas fa-location-arrow mr-2"></i>My Location
                </button>
            </div>
        </div>

        <!-- Loading State -->
        <div id="loading" class="hidden text-center mb-8">
            <div class="loading-spinner inline-block w-8 h-8 border-4 border-white/30 border-t-white rounded-full"></div>
            <p class="text-white mt-4">Loading weather data...</p>
        </div>

        <!-- Error Message -->
        <div id="errorMessage" class="hidden mb-8 p-4 bg-red-500/20 text-white rounded-xl backdrop-blur-sm border border-red-500/30">
            <i class="fas fa-exclamation-triangle mr-2"></i>
            <span id="errorText">Unable to fetch weather data. Please try again.</span>
        </div>

        <!-- Current Weather -->
        <div id="currentWeather" class="hidden">
            <!-- Main Weather Card -->
            <div class="weather-card rounded-3xl p-8 mb-8">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
                    <div class="text-center md:text-left">
                        <h2 id="locationName" class="text-3xl font-bold text-white mb-2">New York, NY</h2>
                        <p id="currentDate" class="text-white/70 mb-4"></p>
                        <div class="flex items-center justify-center md:justify-start mb-4">
                            <img id="weatherIcon" src="" alt="Weather Icon" class="weather-icon w-20 h-20 mr-4">
                            <div>
                                <div id="temperature" class="text-6xl font-bold temperature-text">22°C</div>
                                <div id="description" class="text-xl text-white capitalize">Partly Cloudy</div>
                            </div>
                        </div>
                        <div id="feelsLike" class="text-white/80">Feels like 25°C</div>
                    </div>
                    
                    <!-- Weather Details -->
                    <div class="weather-details rounded-2xl p-6">
                        <h3 class="text-xl font-semibold text-white mb-4">Weather Details</h3>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="text-center">
                                <i class="fas fa-tint text-blue-300 text-2xl mb-2"></i>
                                <div class="text-white/70 text-sm">Humidity</div>
                                <div id="humidity" class="text-white font-semibold">65%</div>
                            </div>
                            <div class="text-center">
                                <i class="fas fa-wind text-green-300 text-2xl mb-2"></i>
                                <div class="text-white/70 text-sm">Wind Speed</div>
                                <div id="windSpeed" class="text-white font-semibold">12 km/h</div>
                            </div>
                            <div class="text-center">
                                <i class="fas fa-thermometer-half text-red-300 text-2xl mb-2"></i>
                                <div class="text-white/70 text-sm">Pressure</div>
                                <div id="pressure" class="text-white font-semibold">1013 hPa</div>
                            </div>
                            <div class="text-center">
                                <i class="fas fa-eye text-yellow-300 text-2xl mb-2"></i>
                                <div class="text-white/70 text-sm">Visibility</div>
                                <div id="visibility" class="text-white font-semibold">10 km</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 5-Day Forecast -->
            <div class="weather-card rounded-3xl p-8">
                <h3 class="text-2xl font-bold text-white mb-6">
                    <i class="fas fa-calendar-alt mr-3"></i>5-Day Forecast
                </h3>
                <div id="forecast" class="grid grid-cols-1 md:grid-cols-5 gap-4">
                    <!-- Forecast items will be populated by JavaScript -->
                </div>
            </div>
        </div>

        <!-- Demo Notice -->
        <div class="mt-8 p-4 bg-white/10 rounded-xl text-white/80 text-center backdrop-blur-sm">
            <p class="mb-2"><i class="fas fa-info-circle mr-2"></i><strong>Demo Notice:</strong></p>
            <p class="text-sm">To use this weather app with real data, you need to get a free API key from <a href="https://openweathermap.org/api" target="_blank" class="text-yellow-300 hover:text-yellow-200">OpenWeatherMap</a> and replace the API_KEY variable in the JavaScript code.</p>
        </div>
    </div>

    <script>
        // Replace with your OpenWeatherMap API key
        const API_KEY = 'your_api_key_here';
        const API_BASE_URL = 'https://api.openweathermap.org/data/2.5';
        
        // Demo data for when API key is not available
        const DEMO_DATA = {
            current: {
                name: 'Demo City',
                main: {
                    temp: 22,
                    feels_like: 25,
                    humidity: 65,
                    pressure: 1013
                },
                weather: [{
                    main: 'Clouds',
                    description: 'partly cloudy',
                    icon: '02d'
                }],
                wind: {
                    speed: 3.33
                },
                visibility: 10000
            },
            forecast: {
                list: [
                    {
                        dt_txt: new Date(Date.now() + 86400000).toISOString(),
                        main: { temp: 24 },
                        weather: [{ main: 'Clear', icon: '01d' }]
                    },
                    {
                        dt_txt: new Date(Date.now() + 172800000).toISOString(),
                        main: { temp: 19 },
                        weather: [{ main: 'Rain', icon: '10d' }]
                    },
                    {
                        dt_txt: new Date(Date.now() + 259200000).toISOString(),
                        main: { temp: 21 },
                        weather: [{ main: 'Clouds', icon: '03d' }]
                    },
                    {
                        dt_txt: new Date(Date.now() + 345600000).toISOString(),
                        main: { temp: 26 },
                        weather: [{ main: 'Clear', icon: '01d' }]
                    },
                    {
                        dt_txt: new Date(Date.now() + 432000000).toISOString(),
                        main: { temp: 23 },
                        weather: [{ main: 'Clouds', icon: '02d' }]
                    }
                ]
            }
        };

        function showLoading() {
            document.getElementById('loading').classList.remove('hidden');
            document.getElementById('currentWeather').classList.add('hidden');
            document.getElementById('errorMessage').classList.add('hidden');
        }

        function hideLoading() {
            document.getElementById('loading').classList.add('hidden');
        }

        function showError(message) {
            document.getElementById('errorText').textContent = message;
            document.getElementById('errorMessage').classList.remove('hidden');
            document.getElementById('currentWeather').classList.add('hidden');
            hideLoading();
        }

        function showWeather() {
            document.getElementById('currentWeather').classList.remove('hidden');
            document.getElementById('errorMessage').classList.add('hidden');
            hideLoading();
        }

        function formatDate(date) {
            return date.toLocaleDateString('en-US', {
                weekday: 'long',
                year: 'numeric',
                month: 'long',
                day: 'numeric'
            });
        }

        function getWeatherIcon(iconCode) {
            return `https://openweathermap.org/img/wn/${iconCode}@2x.png`;
        }

        function updateCurrentWeather(data) {
            document.getElementById('locationName').textContent = data.name;
            document.getElementById('currentDate').textContent = formatDate(new Date());
            document.getElementById('temperature').textContent = `${Math.round(data.main.temp)}°C`;
            document.getElementById('description').textContent = data.weather[0].description;
            document.getElementById('feelsLike').textContent = `Feels like ${Math.round(data.main.feels_like)}°C`;
            document.getElementById('humidity').textContent = `${data.main.humidity}%`;
            document.getElementById('windSpeed').textContent = `${Math.round(data.wind.speed * 3.6)} km/h`;
            document.getElementById('pressure').textContent = `${data.main.pressure} hPa`;
            document.getElementById('visibility').textContent = `${Math.round(data.visibility / 1000)} km`;
            document.getElementById('weatherIcon').src = getWeatherIcon(data.weather[0].icon);
        }

        function updateForecast(data) {
            const forecastContainer = document.getElementById('forecast');
            forecastContainer.innerHTML = '';

            // Get one forecast per day (at 12:00 PM if available)
            const dailyForecasts = [];
            const processedDates = new Set();

            data.list.forEach(item => {
                const date = new Date(item.dt * 1000);
                const dateString = date.toDateString();
                
                if (!processedDates.has(dateString) && dailyForecasts.length < 5) {
                    dailyForecasts.push(item);
                    processedDates.add(dateString);
                }
            });

            dailyForecasts.forEach(day => {
                const date = new Date(day.dt * 1000);
                const dayName = date.toLocaleDateString('en-US', { weekday: 'short' });
                const temp = Math.round(day.main.temp);
                const icon = day.weather[0].icon;
                const description = day.weather[0].main;

                const forecastCard = document.createElement('div');
                forecastCard.className = 'forecast-card rounded-xl p-4 text-center';
                forecastCard.innerHTML = `
                    <div class="text-white/80 font-medium mb-2">${dayName}</div>
                    <img src="${getWeatherIcon(icon)}" alt="${description}" class="w-12 h-12 mx-auto mb-2">
                    <div class="text-white font-bold text-lg">${temp}°C</div>
                    <div class="text-white/70 text-sm capitalize">${description}</div>
                `;
                forecastContainer.appendChild(forecastCard);
            });
        }

        async function fetchWeatherData(lat, lon) {
            if (API_KEY === 'your_api_key_here') {
                // Use demo data when API key is not set
                setTimeout(() => {
                    updateCurrentWeather(DEMO_DATA.current);
                    updateForecast(DEMO_DATA.forecast);
                    showWeather();
                }, 1000);
                return;
            }

            try {
                const [currentResponse, forecastResponse] = await Promise.all([
                    fetch(`${API_BASE_URL}/weather?lat=${lat}&lon=${lon}&appid=${API_KEY}&units=metric`),
                    fetch(`${API_BASE_URL}/forecast?lat=${lat}&lon=${lon}&appid=${API_KEY}&units=metric`)
                ]);

                if (!currentResponse.ok || !forecastResponse.ok) {
                    throw new Error('Weather data not available');
                }

                const currentData = await currentResponse.json();
                const forecastData = await forecastResponse.json();

                updateCurrentWeather(currentData);
                updateForecast(forecastData);
                showWeather();
            } catch (error) {
                showError('Unable to fetch weather data. Please check your internet connection.');
            }
        }

        async function fetchWeatherByCity(city) {
            if (API_KEY === 'your_api_key_here') {
                // Use demo data when API key is not set
                DEMO_DATA.current.name = city || 'Demo City';
                setTimeout(() => {
                    updateCurrentWeather(DEMO_DATA.current);
                    updateForecast(DEMO_DATA.forecast);
                    showWeather();
                }, 1000);
                return;
            }

            try {
                const response = await fetch(`${API_BASE_URL}/weather?q=${city}&appid=${API_KEY}&units=metric`);
                
                if (!response.ok) {
                    throw new Error('City not found');
                }

                const data = await response.json();
                await fetchWeatherData(data.coord.lat, data.coord.lon);
            } catch (error) {
                showError(`Unable to find weather data for "${city}". Please check the city name.`);
            }
        }

        function getCurrentLocation() {
            showLoading();
            
            if (!navigator.geolocation) {
                showError('Geolocation is not supported by this browser.');
                return;
            }

            navigator.geolocation.getCurrentPosition(
                position => {
                    const { latitude, longitude } = position.coords;
                    fetchWeatherData(latitude, longitude);
                },
                error => {
                    showError('Unable to retrieve your location. Please enter a city name manually.');
                }
            );
        }

        function searchWeather() {
            const city = document.getElementById('locationInput').value.trim();
            
            if (!city) {
                showError('Please enter a city name.');
                return;
            }

            showLoading();
            fetchWeatherByCity(city);
        }

        // Event listeners
        document.getElementById('locationInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                searchWeather();
            }
        });

        // Initialize with demo data
        window.addEventListener('load', function() {
            updateCurrentWeather(DEMO_DATA.current);
            updateForecast(DEMO_DATA.forecast);
            showWeather();
        });
    </script>
</body>
</html># PRODIGY_Wb_05
task 05 of my internship on web development at infotech
