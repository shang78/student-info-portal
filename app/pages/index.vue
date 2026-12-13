<script setup>
const students = [
  { name: 'Jane Doe', age: 20, course: 'Computer Science', year: '2nd Year', email: 'jane@gmail.com' },
  { name: 'Alisson Miller', age: 21, course: 'Information Technology', year: '3rd Year', email: 'alisson@gmail.com' },
  { name: 'Charlie Brown', age: 19, course: 'Information Systems', year: '1st Year', email: 'charlie@gmail.com' }
]
</script>

<template>
  <div class="min-h-screen flex flex-col bg-red-100 font-sans">
    
    <AppHeader />
    
    <main class="flex-grow max-w-5xl mx-auto p-6 w-full mt-6">
      
      <InfoCard 
        title="Welcome to the Student Portal" 
        description="Welcome to the Student Information Portal. Browse our directory to explore the academic profiles, courses, and contact details of our students."
        class="mb-8"
      />
      
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-10">
        <StudentCard 
          v-for="student in students" 
          :key="student.email"
          :name="student.name"
          :age="student.age"
          :course="student.course"
          :year="student.year"
          :email="student.email"
        />
      </div>

      <div class="flex gap-4 justify-center">
        <AppButton label="View All Students" color="rose" />
        <AppButton label="Add New Student" color="pink" />
        <AppButton label="Delete Records" color="red" />
      </div>
      
    </main>

    <AppFooter />
  </div>
</template>