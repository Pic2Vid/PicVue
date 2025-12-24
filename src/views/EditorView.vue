<!-- eslint-disable vue/multi-word-component-names -->
<template>
  <div class="container">
    <el-card shadow="hover" class="panel">

      <h2 class="title">🎬 ComfyUI 人物视频生成</h2>

      <!-- 人物图 -->
      <el-upload
        drag
        action="#"
        :auto-upload="false"
        :on-change="onPersonChange"
      >
        <div class="el-upload__text">
          上传 <b>人物图片</b>
        </div>
      </el-upload>

      <!-- 背景图 -->
      <el-upload
        drag
        action="#"
        style="margin-top:15px"
        :auto-upload="false"
        :on-change="onBgChange"
      >
        <div class="el-upload__text">
          上传 <b>背景图片</b>
        </div>
      </el-upload>

      <!-- 预览 -->
      <div class="preview" v-if="personPreview || bgPreview">
        <div v-if="personPreview">
          <h4>人物预览</h4>
          <img :src="personPreview" />
        </div>
        <div v-if="bgPreview">
          <h4>背景预览</h4>
          <img :src="bgPreview" />
        </div>
      </div>

      <!-- 参数 -->
      <el-form label-width="120px" class="form">
        <el-form-item label="宽度">
          <el-input-number v-model="params.width" />
        </el-form-item>

        <el-form-item label="高度">
          <el-input-number v-model="params.height" />
        </el-form-item>

        <el-form-item label="帧数">
          <el-input-number v-model="params.length" />
        </el-form-item>

        <el-form-item label="Batch Size">
          <el-input-number v-model="params.batch_size" />
        </el-form-item>

        <el-form-item label="Prompt">
          <el-input
            type="textarea"
            v-model="params.prompt"
            rows="4"
          />
        </el-form-item>

        <el-form-item label="Negative Prompt">
          <el-input
            type="textarea"
            v-model="params.negative_prompt"
            rows="2"
          />
        </el-form-item>
      </el-form>

      <!-- 生成按钮 -->
      <el-button
        type="primary"
        class="btn"
        :loading="loading"
        @click="generate"
      >
        🚀 开始生成
      </el-button>

      <!-- 视频 -->
      <div v-if="resultVideo" class="video-container">
        <video :src="resultVideo" controls></video>

        <el-button
          type="success"
          style="margin-top:10px"
          @click="downloadVideo"
        >
          ⬇ 下载视频
        </el-button>
      </div>

    </el-card>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "EditorView",

  data() {
    return {
      personFile: null,
      bgFile: null,
      personPreview: null,
      bgPreview: null,

      loading: false,
      resultVideo: null,

      params: {
        width: 480,
        height: 480,
        length: 25,
        batch_size: 1,

        prompt:
          "In the early morning, a girl dressed in a blue and white maid's uniform was walking gracefully on the beach. The camera slowly zoomed in from a distance, capturing the scene where her skirt swayed gently in the breeze. The sunlight shone on the beach, casting a warm golden backlight, and the waves were crashing in the distance. The atmosphere was warm and beautiful, with rich color gradations and shallow depth of field making the background soft.",

        negative_prompt:
          "色调艳丽，过曝，静态，细节模糊不清，字幕，风格，作品，画作，画面，静止，整体发灰，最差质量，低质量，JPEG压缩残留，丑陋的，残缺的，多余的手指，画得不好的手部，画得不好的脸部，畸形的，毁容的，形态畸形的肢体，手指融合，静止不动的画面，杂乱的背景，三条腿，背景人很多，倒着走"
      }
    };
  },

  methods: {
    onPersonChange(file) {
      this.personFile = file.raw;
      this.personPreview = URL.createObjectURL(file.raw);
    },

    onBgChange(file) {
      this.bgFile = file.raw;
      this.bgPreview = URL.createObjectURL(file.raw);
    },

    async generate() {
      if (!this.personFile || !this.bgFile) {
        this.$message.error("请上传人物图和背景图");
        return;
      }

      const formData = new FormData();
      formData.append("person", this.personFile);
      formData.append("background", this.bgFile);

      Object.keys(this.params).forEach(k => {
        formData.append(k, this.params[k]);
      });

      this.loading = true;
      this.resultVideo = null;

      try {
        const res = await axios.post(
          "http://localhost:8000/generate_video/",
          formData,
          { headers: { "Content-Type": "multipart/form-data" } }
        );

        this.resultVideo =
          "http://localhost:8000" + res.data.preview_url;

        this.$message.success("生成成功！");
      } catch (e) {
        console.error(e);
        this.$message.error("生成失败");
      }

      this.loading = false;
    },

    async downloadVideo() {
      const filename = this.resultVideo.split("/").pop();
      window.open(
        `http://localhost:8000/download_video/${filename}`,
        "_blank"
      );
    }
  }
};
</script>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  padding: 30px;
}
.panel {
  width: 650px;
}
.preview img {
  max-width: 100%;
  margin-bottom: 10px;
}
video {
  width: 100%;
  margin-top: 20px;
}
.btn {
  width: 100%;
  margin-top: 15px;
}
</style>
