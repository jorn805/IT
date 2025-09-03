<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Squad Website</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans">
  <!-- Header -->
  <header class="bg-gradient-to-r from-blue-600 to-indigo-700 text-white p-6 shadow-lg">
    <div class="container mx-auto flex flex-col md:flex-row justify-between items-center">
      <h1 class="text-3xl font-bold">Team NextLayer</h1>
      <p class="mt-2 md:mt-0 text-lg italic">“Building IT, Layer by Layer”</p>
    </div>
  </header>

  <!-- Hero section -->
  <section class="bg-white py-12 shadow-md">
    <div class="container mx-auto text-center">
      <h2 class="text-4xl font-bold mb-4">Welkom bij onze Squad</h2>
      <p class="text-lg text-gray-600 max-w-2xl mx-auto">
        Wij zijn een groep beginnende IT’ers die samen leren, bouwen en groeien. Onze missie is om
        een solide IT-omgeving neer te zetten en klaar te zijn voor toekomstige uitdagingen.
      </p>
    </div>
  </section>

  <!-- Team Section -->
  <section class="py-12 container mx-auto">
    <h2 class="text-2xl font-bold text-center mb-8">Ons Team</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <!-- Team Member -->
      <div class="bg-white rounded-2xl shadow-lg p-6 text-center">
        <img src="https://via.placeholder.com/150" alt="Team member" class="w-24 h-24 rounded-full mx-auto mb-4">
        <h3 class="text-xl font-semibold">Naam 1</h3>
        <p class="text-gray-500">Scrum Master</p>
      </div>
      <div class="bg-white rounded-2xl shadow-lg p-6 text-center">
        <img src="https://via.placeholder.com/150" alt="Team member" class="w-24 h-24 rounded-full mx-auto mb-4">
        <h3 class="text-xl font-semibold">Naam 2</h3>
        <p class="text-gray-500">Developer</p>
      </div>
      <div class="bg-white rounded-2xl shadow-lg p-6 text-center">
        <img src="https://via.placeholder.com/150" alt="Team member" class="w-24 h-24 rounded-full mx-auto mb-4">
        <h3 class="text-xl font-semibold">Naam 3</h3>
        <p class="text-gray-500">System Engineer</p>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section class="bg-indigo-700 text-white py-12">
    <div class="container mx-auto text-center">
      <h2 class="text-2xl font-bold mb-4">Contact</h2>
      <p class="mb-6">Neem contact met ons op voor vragen of samenwerkingen!</p>
      <a href="mailto:team@squad.nl" class="bg-white text-indigo-700 px-6 py-3 rounded-xl font-semibold shadow hover:bg-gray-200 transition">Mail ons</a>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-gray-400 py-6 text-center">
    <p>&copy; 2025 Team NextLayer - Alle rechten voorbehouden</p>
  </footer>
</body>
</html>
