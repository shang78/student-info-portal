<template>
  <div class="min-h-screen flex flex-col bg-red-100 font-sans">
    
    <AppHeader />
    
    <main class="flex-grow max-w-5xl mx-auto p-6 w-full mt-6">
      
      <div class="text-center mb-10">
        <h1 class="text-4xl font-bold text-rose-900 mb-4">About the Student Portal</h1>
        <p class="text-lg text-gray-700 max-w-2xl mx-auto">
          Designed to bridge the gap between students and their academic records, our portal provides a seamless, organized, and easily accessible directory for the entire campus community.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
        
        <InfoCard 
          title="Our Mission" 
          description="To provide a seamless and efficient way for faculty, staff, and students to access and manage essential academic information without the hassle of paperwork."
        />

        <InfoCard 
          title="Our Vision" 
          description="To foster a highly connected and well-informed academic community by utilizing modern web technologies to keep everyone updated on student progress and achievements."
        />

        <InfoCard 
          title="What You Can Do Here" 
          description="Browse through our student directory to view current courses, year levels, and contact details. Whether you are a professor looking up a student or a classmate connecting with a peer, everything is just a click away."
        />

        <InfoCard 
          title="Need Help?" 
          description="If you encounter any issues with the portal or notice incorrect information on a student profile, please reach out to the university IT support desk for immediate assistance."
        />

      </div>

      <div class="flex gap-4 justify-center mt-10">
        <AppButton label="Go Back Home" color="rose" @click="$router.push('/')" />
        <AppButton label="Contact Support" color="pink" />
      </div>
      
    </main>

    <AppFooter />
  </div>
</template>