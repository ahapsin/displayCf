<template>
    <div class="flex h-screen w-screen overflow-hidden bg-cover bg-black p-4" style="background-image: url('https://images.unsplash.com/photo-1560179707-f14e90ef3623?q=80&w=873&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D');">
        <div class="flex">
            <div class="w-4/5 flex flex-col gap-4">
                <div class="aspect-video ">
                    <video class="object-cover w-full h-full rounded-xl" autoplay loop playsinline>
                        <source src="/src/demo1.webm" />
                        Your browser does not support the video tag.
                    </video>
                </div>
                <div class="w-full">
                <UCard class="h-full">
                    <template #header>
                        <span class="font-bold text-2xl">TABUNGAN CAHAYA FAJAR</span>
                    </template>

                    <div class="grid gap-4 w-full">
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-full" />
                            <USkeleton class="h-4 w-[200px]" />
                             <USkeleton class="h-4 w-[100px]" />
                        </div>
                    </div>
                </UCard>
            </div>
            </div>
            <div class="grid w-2/5 px-4 gap-4">
                <UCard class="">
                    <template #header>
                        <span class="font-bold text-2xl">DEPOSITO</span>
                    </template>

                    <div class="grid gap-4 w-full">
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-full" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-[250px]" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-[250px]" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                    </div>
                </UCard>
                <UCard class="">
                    <template #header>
                        <span class="font-bold text-2xl">TABUNGANKU</span>
                    </template>

                    <div class="grid gap-4 w-full">
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-full" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-[250px]" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                        <div class="grid gap-2">
                            <USkeleton class="h-4 w-[250px]" />
                            <USkeleton class="h-4 w-[200px]" />
                        </div>
                    </div>
                </UCard>
            </div>
        </div>
    </div>

</template>