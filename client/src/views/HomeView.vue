<script setup lang="ts">
import { hcWithType } from "server/dist/client";
import type { ApiResponse } from "shared";
import { Button } from "@/components/ui/button";
import { ref } from "vue";
import beaver from "@/assets/beaver.svg";

const SERVER_URL = import.meta.env.VITE_SERVER_URL || "http://localhost:3000";

const client = hcWithType(SERVER_URL) as any;

const data = ref<ApiResponse | undefined>();

async function sendRequest() {
  try {
    const res = await client.hello.$get();
    if (!res.ok) {
      console.log("Error fetching data");
      return;
    }
    const json = await res.json();
    data.value = json;
  } catch (error) {
    console.log(error);
  }
}
</script>

<template>
  <div
    class="mx-auto flex min-h-screen max-w-xl flex-col items-center justify-center gap-6">
    <a
      href="https://github.com/stevedylandev/bhvr"
      rel="noopener"
      target="_blank">
      <img
        alt="beaver logo"
        class="h-16 w-16 cursor-pointer"
        :src="beaver" />
    </a>
    <h1 class="font-black text-5xl">bhvr</h1>
    <h2 class="font-bold text-2xl">Bun + Hono + Vite + React</h2>
    <p>A typesafe fullstack monorepo</p>
    <div class="flex items-center gap-4">
      <Button @click="sendRequest">Call API</Button>
      <Button
        asChild
        variant="secondary">
        <a
          href="https://bhvr.dev"
          rel="noopener"
          target="_blank">
          Docs
        </a>
      </Button>
    </div>
    <div
      class="rounded-md border-4 px-8 py-4"
      v-if="data">
      <p>Message: {{ data.message }}</p>
      <p>Success: {{ data.success }}</p>
    </div>
  </div>
</template>
