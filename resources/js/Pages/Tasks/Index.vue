<script setup>
import { ref, computed } from 'vue';
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, useForm, router } from '@inertiajs/vue3';

const props = defineProps(['tasks']);

const showModal = ref(false);
const editingTask = ref(null);
const activeFilter = ref('all');

const form = useForm({
    title: '',
    description: '',
    status: 'pending',
});

const openCreate = () => {
    editingTask.value = null;
    form.reset();
    showModal.value = true;
};

const openEdit = (task) => {
    editingTask.value = task;
    form.title = task.title;
    form.description = task.description ?? '';
    form.status = task.status;
    showModal.value = true;
};

const closeModal = () => {
    showModal.value = false;
    editingTask.value = null;
    form.reset();
};

const submit = () => {
    if (editingTask.value) {
        form.put(route('tasks.update', editingTask.value.id), {
            onSuccess: closeModal,
        });
    } else {
        form.post(route('tasks.store'), {
            onSuccess: closeModal,
        });
    }
};

const deleteTask = (task) => {
    if (confirm('Delete this task?')) {
        router.delete(route('tasks.delete', task.id));
    }
};

const filteredTasks = computed(() => {
    if (activeFilter.value === 'all') return props.tasks;
    return props.tasks.filter(t => t.status === activeFilter.value);
});

const statusLabel = {
    pending:     'Pending',
    in_progress: 'In Progress',
    completed:   'Completed',
};

const statusBadge = {
    pending:     'bg-amber-100 text-amber-700',
    in_progress: 'bg-indigo-100 text-indigo-700',
    completed:   'bg-emerald-100 text-emerald-700',
};

const cardAccent = {
    pending:     'bg-amber-400',
    in_progress: 'bg-indigo-500',
    completed:   'bg-emerald-500',
};

const counts = computed(() => ({
    all:         props.tasks.length,
    pending:     props.tasks.filter(t => t.status === 'pending').length,
    in_progress: props.tasks.filter(t => t.status === 'in_progress').length,
    completed:   props.tasks.filter(t => t.status === 'completed').length,
}));

const filters = [
    { key: 'all',         label: 'All' },
    { key: 'pending',     label: 'Pending' },
    { key: 'in_progress', label: 'In Progress' },
    { key: 'completed',   label: 'Completed' },
];
</script>

<template>
    <Head title="Tasks" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="text-xl font-bold text-gray-800 tracking-tight">My Tasks</h2>
        </template>

        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">

            <!-- Filter Bar -->
            <div class="flex flex-wrap items-center gap-2 mb-6">
                <button
                    v-for="f in filters"
                    :key="f.key"
                    @click="activeFilter = f.key"
                    :class="[
                        'flex items-center gap-2 px-4 py-1.5 rounded-full text-sm font-medium border transition',
                        activeFilter === f.key
                            ? 'bg-indigo-600 border-indigo-600 text-white'
                            : 'bg-white border-gray-200 text-gray-500 hover:border-indigo-400 hover:text-indigo-600'
                    ]"
                >
                    {{ f.label }}
                    <span :class="[
                        'text-xs rounded-full px-2 py-0.5 font-semibold',
                        activeFilter === f.key ? 'bg-white/20 text-white' : 'bg-gray-100 text-gray-400'
                    ]">
                        {{ counts[f.key] }}
                    </span>
                </button>

                <!-- New Task Button -->
                <button
                    @click="openCreate"
                    class="ml-auto flex items-center gap-1.5 px-4 py-2 bg-gray-900 hover:bg-gray-700 text-white text-sm font-semibold rounded-lg transition"
                >
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-4 h-4">
                        <path d="M10.75 4.75a.75.75 0 0 0-1.5 0v4.5h-4.5a.75.75 0 0 0 0 1.5h4.5v4.5a.75.75 0 0 0 1.5 0v-4.5h4.5a.75.75 0 0 0 0-1.5h-4.5v-4.5Z" />
                    </svg>
                    New Task
                </button>
            </div>

            <!-- Task Grid -->
            <div v-if="filteredTasks.length > 0" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
                <div
                    v-for="task in filteredTasks"
                    :key="task.id"
                    class="bg-white rounded-xl border border-gray-100 shadow-sm hover:shadow-md hover:-translate-y-0.5 transition-all duration-200 overflow-hidden flex flex-col"
                >
                    <!-- Accent Strip -->
                    <div :class="['h-1 w-full', cardAccent[task.status]]"></div>

                    <div class="p-4 flex flex-col flex-1">
                        <!-- Top Row -->
                        <div class="flex items-center justify-between mb-3">
                            <span :class="['text-xs font-semibold uppercase tracking-wide px-2.5 py-1 rounded-full', statusBadge[task.status]]">
                                {{ statusLabel[task.status] }}
                            </span>
                            <div class="flex items-center gap-1">
                                <!-- Edit -->
                                <button
                                    @click="openEdit(task)"
                                    class="w-8 h-8 flex items-center justify-center rounded-lg bg-gray-50 text-gray-400 hover:bg-indigo-50 hover:text-indigo-600 transition"
                                    title="Edit"
                                >
                                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-4 h-4">
                                        <path d="m5.433 13.917 1.262-3.155A4 4 0 0 1 7.58 9.42l6.92-6.918a2.121 2.121 0 0 1 3 3l-6.92 6.918c-.383.383-.84.685-1.343.886l-3.154 1.262a.5.5 0 0 1-.65-.65Z" />
                                        <path d="M3.5 5.75c0-.69.56-1.25 1.25-1.25H10A.75.75 0 0 0 10 3H4.75A2.75 2.75 0 0 0 2 5.75v9.5A2.75 2.75 0 0 0 4.75 18h9.5A2.75 2.75 0 0 0 17 15.25V10a.75.75 0 0 0-1.5 0v5.25c0 .69-.56 1.25-1.25 1.25h-9.5c-.69 0-1.25-.56-1.25-1.25v-9.5Z" />
                                    </svg>
                                </button>
                                <!-- Delete -->
                                <button
                                    @click="deleteTask(task)"
                                    class="w-8 h-8 flex items-center justify-center rounded-lg bg-gray-50 text-gray-400 hover:bg-red-50 hover:text-red-500 transition"
                                    title="Delete"
                                >
                                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-4 h-4">
                                        <path fill-rule="evenodd" d="M8.75 1A2.75 2.75 0 0 0 6 3.75v.443c-.795.077-1.584.176-2.365.298a.75.75 0 1 0 .23 1.482l.149-.022.841 10.518A2.75 2.75 0 0 0 7.596 19h4.807a2.75 2.75 0 0 0 2.742-2.53l.841-10.52.149.023a.75.75 0 0 0 .23-1.482A41.03 41.03 0 0 0 14 4.193V3.75A2.75 2.75 0 0 0 11.25 1h-2.5ZM10 4c.84 0 1.673.025 2.5.075V3.75c0-.69-.56-1.25-1.25-1.25h-2.5c-.69 0-1.25.56-1.25 1.25v.325C8.327 4.025 9.16 4 10 4ZM8.58 7.72a.75.75 0 0 0-1.5.06l.3 7.5a.75.75 0 1 0 1.5-.06l-.3-7.5Zm4.34.06a.75.75 0 1 0-1.5-.06l-.3 7.5a.75.75 0 1 0 1.5.06l.3-7.5Z" clip-rule="evenodd" />
                                    </svg>
                                </button>
                            </div>
                        </div>

                        <!-- Title -->
                        <h3 class="text-base font-semibold text-gray-800 leading-snug mb-1">{{ task.title }}</h3>

                        <!-- Description -->
                        <p v-if="task.description" class="text-sm text-gray-500 leading-relaxed line-clamp-3">
                            {{ task.description }}
                        </p>
                    </div>
                </div>
            </div>

            <!-- Empty State -->
            <div v-else class="flex flex-col items-center justify-center py-24 text-center gap-4">
                <div class="w-16 h-16 rounded-2xl bg-gray-100 flex items-center justify-center">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-8 h-8 text-gray-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2M9 5a2 2 0 0 0 2 2h2a2 2 0 0 0 2-2M9 5a2 2 0 0 1 2-2h2a2 2 0 0 1 2 2" />
                    </svg>
                </div>
                <p class="text-gray-400 text-sm">No tasks found.</p>
                <button
                    @click="openCreate"
                    class="px-4 py-2 bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold rounded-lg transition"
                >
                    Add your first task
                </button>
            </div>
        </div>

        <!-- Modal -->
        <Teleport to="body">
            <Transition
                enter-active-class="transition duration-200 ease-out"
                enter-from-class="opacity-0"
                enter-to-class="opacity-100"
                leave-active-class="transition duration-150 ease-in"
                leave-from-class="opacity-100"
                leave-to-class="opacity-0"
            >
                <div
                    v-if="showModal"
                    class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-gray-900/50 backdrop-blur-sm"
                    @click.self="closeModal"
                >
                    <div class="w-full max-w-md bg-white rounded-2xl shadow-xl overflow-hidden">

                        <!-- Modal Header -->
                        <div class="flex items-center justify-between px-6 py-4 border-b border-gray-100">
                            <h3 class="text-base font-bold text-gray-800">
                                {{ editingTask ? 'Edit Task' : 'New Task' }}
                            </h3>
                            <button
                                @click="closeModal"
                                class="w-8 h-8 flex items-center justify-center rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-500 transition"
                            >
                                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="w-4 h-4">
                                    <path d="M6.28 5.22a.75.75 0 0 0-1.06 1.06L8.94 10l-3.72 3.72a.75.75 0 1 0 1.06 1.06L10 11.06l3.72 3.72a.75.75 0 1 0 1.06-1.06L11.06 10l3.72-3.72a.75.75 0 0 0-1.06-1.06L10 8.94 6.28 5.22Z" />
                                </svg>
                            </button>
                        </div>

                        <!-- Modal Body -->
                        <div class="px-6 py-5 flex flex-col gap-4">

                            <!-- Title Field -->
                            <div class="flex flex-col gap-1.5">
                                <label class="text-xs font-semibold text-gray-600 uppercase tracking-wide">
                                    Title <span class="text-red-500">*</span>
                                </label>
                                <input
                                    v-model="form.title"
                                    type="text"
                                    placeholder="What needs to be done?"
                                    :class="[
                                        'w-full px-3 py-2.5 text-sm rounded-lg border bg-gray-50 text-gray-800 outline-none transition',
                                        form.errors.title
                                            ? 'border-red-400 focus:ring-2 focus:ring-red-200'
                                            : 'border-gray-200 focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100 focus:bg-white'
                                    ]"
                                />
                                <p v-if="form.errors.title" class="text-xs text-red-500">{{ form.errors.title }}</p>
                            </div>

                            <!-- Description Field -->
                            <div class="flex flex-col gap-1.5">
                                <label class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Description</label>
                                <textarea
                                    v-model="form.description"
                                    placeholder="Add some details..."
                                    rows="3"
                                    class="w-full px-3 py-2.5 text-sm rounded-lg border border-gray-200 bg-gray-50 text-gray-800 outline-none resize-none transition focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100 focus:bg-white"
                                ></textarea>
                            </div>

                            <!-- Status Field -->
                            <div class="flex flex-col gap-1.5">
                                <label class="text-xs font-semibold text-gray-600 uppercase tracking-wide">Status</label>
                                <select
                                    v-model="form.status"
                                    class="w-full px-3 py-2.5 text-sm rounded-lg border border-gray-200 bg-gray-50 text-gray-800 outline-none transition focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100 focus:bg-white"
                                >
                                    <option value="pending">Pending</option>
                                    <option value="in_progress">In Progress</option>
                                    <option value="completed">Completed</option>
                                </select>
                            </div>
                        </div>

                        <!-- Modal Footer -->
                        <div class="flex items-center justify-end gap-2 px-6 py-4 bg-gray-50 border-t border-gray-100">
                            <button
                                @click="closeModal"
                                class="px-4 py-2 text-sm font-medium text-gray-600 bg-white border border-gray-200 rounded-lg hover:bg-gray-50 transition"
                            >
                                Cancel
                            </button>
                            <button
                                @click="submit"
                                :disabled="form.processing"
                                class="px-5 py-2 text-sm font-semibold text-white bg-indigo-600 rounded-lg hover:bg-indigo-700 disabled:opacity-50 disabled:cursor-not-allowed transition"
                            >
                                {{ editingTask ? 'Save Changes' : 'Create Task' }}
                            </button>
                        </div>
                    </div>
                </div>
            </Transition>
        </Teleport>
    </AuthenticatedLayout>
</template>