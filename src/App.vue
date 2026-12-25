<script setup>
import AppHeader from "./components/AppHeader.vue";
import AppFooter from "./components/AppFooter.vue";

import axios from "axios";
import { ref, computed, onMounted } from "vue";

const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

// 判斷是否登入
const isAuth = ref(false);

// 帳號密碼
const formData = ref({
  username: "",
  password: "",
});

const products = ref([]);
const tempProduct = ref(null);

// 把主圖跟附圖合併在一起
const allImages = computed(() => {
  if (!tempProduct.value) return [];
  const list = [];
  if (tempProduct.value.imageUrl) list.push(tempProduct.value.imageUrl);
  if (Array.isArray(tempProduct.value.imagesUrl)) {
    tempProduct.value.imagesUrl.forEach((url) => {
      if (url && !list.includes(url)) list.push(url);
    });
  }
  return list;
});

// 打登入API
// API: /v2/admin/signin
const handleSubmit = async () => {
  try {
    const response = await axios.post(
      `${API_BASE}/admin/signin`,
      formData.value,
    );

    const { token, expired } = response.data;

    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;
    axios.defaults.headers.common.Authorization = token;

    await getProducts();
    isAuth.value = true;
  } catch (error) {
    console.log(error.response?.data?.message);
  }
};

// 取得產品列表
// API: /v2/api/{api_path}/admin/products
const getProducts = async () => {
  try {
    const response = await axios.get(
      `${API_BASE}/api/${API_PATH}/admin/products`,
    );
    products.value = response.data.products;
  } catch (error) {
    console.log(error.response?.data?.message);
  }
};

// 確認是否已經登入
// API: /v2/api/user/check
const checkLogin = async () => {
  try {
    // 從 cookie 中取得token
    const token = document.cookie
      .split("; ")
      .find((row) => row.startsWith("hexToken="))
      ?.split("=")[1];

    if (!token) return;
    axios.defaults.headers.common.Authorization = token;

    await axios.post(`${API_BASE}/api/user/check`);
    await getProducts();
    isAuth.value = true;
  } catch (error) {
    console.log(error.response?.data?.message);
  }
};

// 渲染完成後呼叫 checkLogin()
onMounted(() => checkLogin());
</script>

<template>
  <div class="d-flex flex-column min-vh-100">
    <AppHeader title="產品管理後台" />
    <!--尚未登入時的介面-->
    <div v-if="!isAuth" class="container login">
      <div class="row justify-content-center">
        <h1 class="h3 mb-3 font-weight-normal">請先登入</h1>
        <div class="col-8">
          <form id="form" class="form-signin" @submit.prevent="handleSubmit">
            <div class="form-floating mb-3">
              <input
                type="email"
                class="form-control"
                id="username"
                placeholder="name@example.com"
                v-model="formData.username"
                required
                autofocus
              />
              <label for="username">Email address</label>
            </div>
            <div class="form-floating">
              <input
                type="password"
                class="form-control"
                id="password"
                placeholder="Password"
                v-model="formData.password"
                required
              />
              <label for="password">Password</label>
            </div>
            <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
              登入
            </button>
          </form>
        </div>
      </div>
      <p class="mt-5 mb-3 text-muted">&copy; 2026~∞ - 六角學院</p>
    </div>

    <!--已登入時的介面-->
    <div v-else>
      <div class="container">
        <div class="row py-3">
          <div class="col-md-6">
            <h2>產品列表</h2>
            <table class="table table-hover mt-4">
              <thead>
                <tr>
                  <th width="150">產品名稱</th>
                  <th width="120">原價</th>
                  <th width="120">售價</th>
                  <th width="150">是否啟用</th>
                  <th width="120">查看細節</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="product in products" :key="product.id">
                  <td width="150">{{ product.title }}</td>
                  <td width="120">
                    {{ product.origin_price }}
                  </td>
                  <td width="120" class="text-danger">
                    {{ product.price }}
                  </td>
                  <td width="150">
                    <span class="text-success" v-if="product.is_enabled"
                      >啟用</span
                    >
                    <span v-else>未啟用</span>
                  </td>
                  <td width="120">
                    <button
                      type="button"
                      class="btn btn-primary"
                      @click="tempProduct = product"
                    >
                      查看細節
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
            <p class="mt-5">
              目前有 <span>{{ products.length }}</span> 項產品
            </p>
          </div>
          <div class="col-md-6">
            <h2 class="mb-4">產品細節</h2>
            <template v-if="tempProduct">
              <div class="card mb-3">
                <div
                  id="carouselExampleIndicators"
                  class="carousel slide card-img-top"
                >
                  <div class="carousel-indicators">
                    <button
                      v-for="(img, index) in allImages"
                      :key="'ind-' + index"
                      type="button"
                      data-bs-target="#carouselExampleIndicators"
                      :data-bs-slide-to="index"
                      :class="{ active: index === 0 }"
                      :aria-current="index === 0 ? 'true' : undefined"
                      :aria-label="`Slide ${index + 1}`"
                    ></button>
                  </div>
                  <div class="carousel-inner rounded">
                    <div
                      v-for="(img, index) in allImages"
                      :key="'img-' + index"
                      :class="['carousel-item', { active: index === 0 }]"
                    >
                      <img
                        :src="img"
                        class="d-block w-100 primary-image"
                        :alt="`${tempProduct.title} 圖片 ${index + 1}`"
                      />
                    </div>
                  </div>
                  <button
                    class="carousel-control-prev"
                    type="button"
                    data-bs-target="#carouselExampleIndicators"
                    data-bs-slide="prev"
                  >
                    <span
                      class="carousel-control-prev-icon"
                      aria-hidden="true"
                    ></span>
                    <span class="visually-hidden">Previous</span>
                  </button>
                  <button
                    class="carousel-control-next"
                    type="button"
                    data-bs-target="#carouselExampleIndicators"
                    data-bs-slide="next"
                  >
                    <span
                      class="carousel-control-next-icon"
                      aria-hidden="true"
                    ></span>
                    <span class="visually-hidden">Next</span>
                  </button>
                </div>
                <div class="card-body">
                  <h5 class="card-title">
                    {{ tempProduct.title }}
                    <span class="badge bg-danger rounded-pill ms-2">{{
                      tempProduct.category
                    }}</span>
                  </h5>
                  <p class="card-text">{{ tempProduct.description }}</p>
                  <p class="card-text">{{ tempProduct.content }}</p>
                  <p class="card-text">數量：{{ tempProduct.num }}</p>
                  <div class="d-flex align-items-center">
                    <p class="card-text me-2 text-danger fs-4 mb-0">
                      {{ tempProduct.price }}
                    </p>
                    <p class="card-text text-secondary mb-0">
                      <del>{{ tempProduct.origin_price }}</del>
                    </p>
                    元 / {{ tempProduct.unit }}
                  </div>
                </div>
              </div>
              <!--             <template v-for="url in tempProduct.imagesUrl" :key="url">
              <img :src="url" alt="副圖" class="images me-2 rounded">
            </template> -->
            </template>
            <template v-else>
              <p class="text-secondary">請選擇一個商品查看</p>
            </template>
          </div>
        </div>
      </div>
    </div>
    <AppFooter brand="Product" :year="2026" class="mt-auto" />
  </div>
</template>
